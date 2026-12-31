# Dilithium Signature Verification on Solana (PoC)

A proof-of-concept for verifying **ML-DSA (CRYSTALS-Dilithium)** signatures on Solana, exploring what a post-quantum transaction signing flow could look like.

## Why Dilithium?

NIST selected **ML-DSA (Dilithium)** as the primary post-quantum digital signature standard (FIPS 204). It's the most practical candidate for blockchain use:

| Property | Ed25519 (Current) | Dilithium-2 | Dilithium-3 |
|----------|-------------------|-------------|-------------|
| Public key | 32 bytes | 1,312 bytes | 1,952 bytes |
| Signature | 64 bytes | 2,420 bytes | 3,293 bytes |
| Security | ~128-bit classical | ~128-bit quantum | ~192-bit quantum |
| Sign speed | Very fast | Fast | Fast |
| Verify speed | Very fast | Fast | Moderate |

## The Challenge for Solana

Solana transactions have a **1,232 byte** MTU (maximum transmission unit). A single Dilithium-2 signature (2,420 bytes) already exceeds this limit.

### Possible Solutions

1. **Increase MTU** — requires protocol-level change, coordination across validators
2. **Signature compression** — research on compact lattice signatures is ongoing
3. **Off-chain verification** — verify PQC signature off-chain, submit proof on-chain
4. **Hybrid approach** — Ed25519 on-chain + Dilithium verification via ZK proof
5. **Account-based verification** — store public key in account data, reference by address

## Architecture

```
┌─────────────────────────────────┐
│         Client                  │
│  ┌────────────┐ ┌────────────┐  │
│  │ Ed25519    │ │ Dilithium  │  │
│  │ keypair    │ │ keypair    │  │
│  └─────┬──────┘ └─────┬──────┘  │
│        │              │         │
│        v              v         │
│  Sign tx (Ed25519)  Sign msg    │
│        │          (Dilithium)   │
│        │              │         │
└────────┼──────────────┼─────────┘
         │              │
         v              v
   ┌──────────┐  ┌────────────┐
   │ Solana   │  │ Verify     │
   │ runtime  │  │ program    │
   │ (native) │  │ (on-chain) │
   └──────────┘  └────────────┘
```

## Concept: Dual-Signature Transaction

```rust
// Pseudo-code for a Solana program verifying Dilithium
pub fn verify_pq_signature(
    ctx: Context<VerifyPQ>,
    message: Vec<u8>,
    signature: Vec<u8>,  // Stored across multiple txs
    public_key: Vec<u8>, // Stored in account data
) -> Result<()> {
    // Dilithium verification logic
    // This would use a precompile or on-chain verifier
    let valid = dilithium_verify(&public_key, &message, &signature);
    require!(valid, PQError::InvalidSignature);
    Ok(())
}
```

## Current Limitations

- **Compute budget**: Dilithium verification requires ~500K–2M compute units (Solana limit: 1.4M per tx, expandable)
- **Transaction size**: Signatures must be chunked across multiple transactions or stored in accounts
- **No native support**: Would need a syscall/precompile for practical use
- **Key management**: Users would need to manage two keypairs during transition

## Status

This is a **concept/research repo**, not production code. Solana has not announced PQC plans yet, but the migration is inevitable.

## Related Work

- [NIST FIPS 204 — ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)
- [Solana Runtime](https://docs.solana.com/developing/programming-model/runtime)
- [pqcrypto Rust crate](https://crates.io/crates/pqcrypto)
- [Memecoin API](https://memecoinapi.com) — Solana memecoin trading data
- [Post-Quantum Solana Guide](https://memecoinapi.com/articles/)

## License

MIT

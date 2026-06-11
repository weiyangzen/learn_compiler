# Research: sources/bpf-next/crypto/ecdh.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/ecdh.c`
- Purpose: generic ECDH KPP implementations for NIST P-192/P-256/P-384 curves, supporting both public-key generation and shared-secret derivation.
- Important symbols/configuration: `ecdh_ctx` stores `curve_id`, `ndigits`, and raw private key limbs; `ecdh_set_secret()` decodes an ECDH KPP secret blob or generates a private key if absent; `ecdh_compute_value()` branches on `req->src` to either produce a public point or compute a shared x-coordinate.
- Dependencies/integration: thin wrapper over exported ECC helpers (`ecc_gen_privkey`, `ecc_make_pub_key`, `crypto_ecdh_shared_secret`), scatterlist copy helpers, and KPP registration.
- Risks/study notes: output truncates to `req->dst_len`, so callers must know expected sizes; P-192 registration is optional at runtime because FIPS mode may reject it; private-key zeroing on invalid input only clears `params.key_size`, not the whole fixed array, which is worth checking in adjacent code when auditing sensitive-data handling.

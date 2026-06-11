# Research: sources/bpf-next/crypto/dh.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/dh.c`
- Purpose: implements generic finite-field Diffie-Hellman KPP plus optional RFC7919 fixed safe-prime template wrappers (`ffdhe2048` … `ffdhe8192`).
- Important symbols/configuration: base DH uses `dh_ctx { p, g, xa }`, `dh_set_secret()`, and `dh_compute_value()` for both public key and shared secret; FIPS logic tightens parameter size and validates peer/public values in `dh_is_pubkey_valid()`; safe-prime wrapper auto-fills `p/g`, can auto-generate a private key with `dh_safe_prime_gen_privkey()`, and forwards requests into a spawned `"dh"` child.
- Dependencies/integration: built on MPI arithmetic, `crypto_dh_encode/decode_key()`, KPP API, kernel RNG (`crypto_stdrng_get_bytes`), and crypto template/spawn infrastructure; fixed prime constants are compiled in under `CONFIG_CRYPTO_DH_RFC7919_GROUPS`.
- Risks/study notes: many error cases intentionally return protocol/security-specific codes (`-EBADMSG`, `-EAGAIN`, `-EINVAL`); FIPS mode materially changes accepted group size and validation behavior; the private-key generation reduction trick avoids division and is worth reading carefully for side-channel/constant-shape reasoning.

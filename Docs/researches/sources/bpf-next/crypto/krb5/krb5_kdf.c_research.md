# Research: sources/bpf-next/crypto/krb5/krb5_kdf.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/krb5/krb5_kdf.c`
- Purpose: generic Kerberos key-derivation helpers shared across enctype families.
- Important symbols: `crypto_krb5_calc_PRFplus()` implements RFC 4402 `PRF+` by concatenating successive `PRF(K, n || S)` blocks; `krb5_derive_Kc()`, `krb5_derive_Ke()`, and `krb5_derive_Ki()` build 5-byte usage constants consisting of big-endian usage plus a seed byte (`KEY_USAGE_SEED_*`) and delegate to profile-specific `calc_K*`.
- Dependencies/integration: depends on the profile vtable in `internal.h` and allocation helpers like `round16()`. It is the shared layer between the public API and RFC-specific derivation functions.
- Risks/study notes: the key point is separation of generic usage-constant formation from enctype-specific PRF/KDF mechanics. The stack buffer for usage constants is aligned to `CRYPTO_MINALIGN`, which matters for some crypto backends.

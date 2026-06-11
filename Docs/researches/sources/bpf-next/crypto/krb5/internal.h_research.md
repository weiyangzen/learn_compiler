# Research: sources/bpf-next/crypto/krb5/internal.h

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/krb5/internal.h`
- Purpose: internal contract for the Kerberos 5 crypto library. It defines the per-enctype/profile interface, convenience sizing macros, selftest data structures, and cross-file prototypes.
- Important symbols: `struct krb5_crypto_profile` is the core vtable covering PRF/KDF functions, AEAD/shash key derivation/loading, encrypt/decrypt, and MIC operations; macros like `krb5_aead_size()`, `krb5_shash_size()`, and `round16()` encode request/digest alignment rules; it declares the supported enctype descriptors and helpers implemented across the RFC-specific files.
- Dependencies/integration: depends on public `<crypto/krb5.h>`, hash/skcipher APIs, and scatterlists. The whole Kerberos implementation is organized around this header.
- Risks/study notes: this is the architectural map for the `krb5/` subtree. Reading the profile interface first makes the RFC-specific files much easier to follow.

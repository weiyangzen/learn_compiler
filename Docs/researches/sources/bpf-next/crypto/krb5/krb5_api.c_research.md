# Research: sources/bpf-next/crypto/krb5/krb5_api.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/krb5/krb5_api.c`
- Purpose: public-facing Kerberos 5 crypto library API and module entry point. It exposes enctype lookup, buffer sizing helpers, and prepared/derived encryption/checksum handles plus encrypt/decrypt/MIC operations.
- Important symbols: `krb5_supported_enctypes[]` enumerates the six supported enctype descriptors; `crypto_krb5_find_enctype()`, `crypto_krb5_how_much_buffer()`, `crypto_krb5_how_much_data()`, and `crypto_krb5_where_is_the_data()` are helper APIs; `crypto_krb5_prepare_encryption()` and `crypto_krb5_prepare_checksum()` derive or load keys and allocate the underlying crypto handles.
- Dependencies/integration: delegates almost all cryptographic behavior through `krb5->profile` methods and the public kernel crypto alloc/setkey APIs. Module init only runs `krb5_selftest()`.
- Risks/study notes: this file is an API façade. The guard checks mostly validate buffer boundaries and transform allocation; actual enctype semantics live in the profile callbacks and enctype descriptor tables.

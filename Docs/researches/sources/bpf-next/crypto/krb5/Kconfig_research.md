# Research: sources/bpf-next/crypto/krb5/Kconfig

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/krb5/Kconfig`
- Purpose: Kconfig entry for the Kerberos 5 crypto library and its optional selftests.
- Important symbols/configuration: `CRYPTO_KRB5` is tristate and selects a large dependency set including `CRYPTO_KRB5ENC`, `AUTHENC`, `HMAC`, `CMAC`, AES/Camellia, CBC/CTS, and SHA1/SHA256/SHA512; `CRYPTO_KRB5_SELFTESTS` is a bool gated on `CRYPTO_KRB5`.
- Dependencies/integration: expresses that this library is a composition layer over existing skcipher/hash/authenc primitives rather than a standalone crypto stack.
- Risks/study notes: the selected algorithms reveal the supported Kerberos enctype families visible in the source files: AES-SHA1, AES-SHA2, and Camellia-CMAC.

# Research: sources/bpf-next/crypto/krb5/Makefile

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/krb5/Makefile`
- Purpose: builds the Kerberos 5 crypto library objects into `krb5.o`.
- Important symbols/configuration: always includes `krb5_kdf.o`, `krb5_api.o`, `rfc3961_simplified.o`, `rfc3962_aes.o`, `rfc6803_camellia.o`, and `rfc8009_aes2.o`; conditionally includes `selftest.o` and `selftest_data.o` under `CONFIG_CRYPTO_KRB5_SELFTESTS`.
- Dependencies/integration: confirms file-level module composition and that selftests are separate translation units.
- Risks/study notes: this file is useful for scoping the subsystem boundary: everything listed here is part of one crypto library module rather than separate algorithm modules.

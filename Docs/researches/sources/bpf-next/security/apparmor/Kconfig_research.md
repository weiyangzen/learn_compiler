# Research: sources/bpf-next/security/apparmor/Kconfig

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/security/apparmor/Kconfig`
- Purpose: declares AppArmor-specific configuration knobs, debug features, introspection/export options, and KUnit coverage.
- Important symbols/configuration: `SECURITY_APPARMOR` selects `AUDIT`, `SECURITY_PATH`, `SECURITYFS`, `SECURITY_NETWORK`; optional debug flags; policy introspection/export/hash toggles; `SECURITY_APPARMOR_KUNIT_TEST`.
- Dependencies/integration: hangs under top-level `SECURITY`; several options select crypto/compression helpers like `CRYPTO_LIB_SHA256`, `ZSTD_COMPRESS`, `ZSTD_DECOMPRESS`.
- Risks/study notes: comments call out memory/load-time tradeoffs for introspection and hashing. Some options are operationally important for checkpoint/restore and debugging, not just developer convenience.

# Research: sources/bpf-next/security/integrity/integrity.h

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/integrity/integrity.h`
- Purpose: central integrity subsystem header defining shared wire/layout structures, keyring IDs, and feature-gated helper prototypes.
- Important symbols: `enum evm_ima_xattr_type`; packed `evm_ima_xattr_data`, `ima_digest_data`, `ima_max_digest_data`, `signature_v2_hdr`, and `ima_file_id`; keyring IDs `INTEGRITY_KEYRING_*`; verification/loading/audit entry points.
- Dependencies/config: heavily conditioned on `CONFIG_INTEGRITY_*`, `CONFIG_IMA_*`, and `CONFIG_EVM_*`; uses crypto hash constants, audit, keyring, LSM, and EFI/secure-boot-adjacent infrastructure.
- Integration role: ABI-sensitive structure definitions here are consumed by IMA/EVM, modsig verification, and platform certificate loading.
- Risks/study notes: packed layouts and `static_assert()` checks show these structs are format-critical; many helpers compile to stubs returning `-EOPNOTSUPP` or no-op, so behavior varies sharply by config.

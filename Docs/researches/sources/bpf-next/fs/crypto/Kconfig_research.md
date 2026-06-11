# Research: sources/bpf-next/fs/crypto/Kconfig

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/crypto/Kconfig`
Purpose: declares fscrypt support and default algorithm selection. Key config: `FS_ENCRYPTION`, `FS_ENCRYPTION_ALGS`, and optional `FS_ENCRYPTION_INLINE_CRYPT`, with dependencies on crypto, keys, and block inline encryption. Integration role: build-time gating for the generic per-file encryption framework used by multiple filesystems.

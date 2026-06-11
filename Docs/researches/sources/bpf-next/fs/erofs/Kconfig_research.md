# Research: sources/bpf-next/fs/erofs/Kconfig

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/Kconfig`
- Purpose: large feature matrix for EROFS build-time configuration.
- Important symbols/configuration: core `CONFIG_EROFS_FS` plus toggles for xattrs, ACLs, security labels, file-backed mode, multiple compression codecs, hardware decompression, fscache on-demand mode, per-CPU workers, and experimental page-cache sharing.
- Dependencies/integration: many `select`s pull in decompression libs (`LZ4`, `XZ`, `ZSTD`, `ZLIB`), `IOMAP`, `NETFS_SUPPORT`, `CACHEFILES`, `CRC32`, etc.
- Risks/study notes: several features are marked experimental or deprecated (`FS_ONDEMAND`, page cache share). The config strongly shapes object composition and codepaths seen in `Makefile` and `internal.h`.

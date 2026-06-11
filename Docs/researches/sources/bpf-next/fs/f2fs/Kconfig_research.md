# Research: sources/bpf-next/fs/f2fs/Kconfig

Source group: `group-003576-e828d4d487f3`
Grouped report: `Docs/researches/groups/group-003576-e828d4d487f3_research.md`

## `sources/bpf-next/fs/f2fs/Kconfig`
- Purpose: build-time feature matrix for F2FS.
- Important configuration: `F2FS_FS` enables the filesystem and selects core dependencies like `BUFFER_HEAD`, `CRC32`, `FS_IOMAP`; xattr/security/ACL/compression features are split into `F2FS_FS_XATTR`, `F2FS_FS_POSIX_ACL`, `F2FS_FS_SECURITY`, `F2FS_FS_COMPRESSION`, plus algorithm toggles `..._LZO`, `..._LZORLE`, `..._LZ4`, `..._LZ4HC`, `..._ZSTD`.
- Other notable options: `F2FS_STAT_FS`, `F2FS_CHECK_FS`, `F2FS_FAULT_INJECTION`, `F2FS_IOSTAT`, `F2FS_UNFAIR_RWSEM`. Several runtime/debug behaviors in the C files are visibly conditioned on these configs.
- Integration role: drives which source files are compiled and which helper libraries are selected; for example xattr support is pulled in automatically for fs encryption.
- Risks: feature combinations matter. Compression algorithms, xattrs, ACLs, and security labels are independently switchable, so code paths must tolerate absent backends.
- Study notes: read together with the Makefile to map symbols to object files.

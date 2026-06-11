# Research: sources/bpf-next/include/linux/fsverity.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/fsverity.h`
Purpose: VFS-facing fs-verity interface between generic `fs/verity/` code and filesystems that store descriptors/Merkle trees. Key symbols/configuration: `struct fsverity_operations`, `FS_VERITY_MAX_DIGEST_SIZE`, `FS_VERITY_MAX_DESCRIPTOR_SIZE`, `fsverity_active()`, `fsverity_get_info()`, ioctl entrypoints, and verification helpers; behavior is gated by `CONFIG_FS_VERITY`. Dependencies/integration: depends on `struct file`, `inode`, `page`/`folio`, `bio`, crypto hash definitions, and `uapi/linux/fsverity.h`; filesystems plug in begin/end enable, descriptor fetch, Merkle I/O, and optional readahead. Risks/study notes: `IS_VERITY()`/`S_VERITY` ordering matters (`smp_mb()` comment), open-path ordering with fscrypt is explicit, and non-verity builds convert many operations into `-EOPNOTSUPP` or no-ops.

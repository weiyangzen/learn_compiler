# Research: sources/bpf-next/fs/erofs/erofs_fs.h

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/erofs_fs.h`
- Purpose: authoritative EROFS on-disk format definition.
- Important symbols: superblock feature bits, `struct erofs_super_block`, inode layouts (`compact`/`extended`), xattr structures, chunk index formats, dirents, compression config records, and compressed-map metadata structures.
- Dependencies/integration: every runtime parser in this subset depends on these exact layouts; `erofs_check_ondisk_layout_definitions()` uses `BUILD_BUG_ON()` to pin ABI sizes.
- Risks: several feature-bit macros intentionally alias old/new meanings (`COMPR_CFGS`/`BIG_PCLUSTER`, `DEVICE_TABLE`/`COMPR_HEAD2`, `FRAGMENTS`/`DEDUPE`) for compatibility/versioning reasons; readers must interpret in context.
- Study notes: this file is the best source for storage format study. Pay attention to `EROFS_DIRENT_NID_METABOX_BIT`, chunk formats, and compressed inode/header structures.

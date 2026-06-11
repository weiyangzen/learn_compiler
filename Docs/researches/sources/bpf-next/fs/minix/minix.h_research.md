# Research: sources/bpf-next/fs/minix/minix.h

Source group: `group-003605-2190d3fc789b`
Grouped report: `Docs/researches/groups/group-003605-2190d3fc789b_research.md`

## `sources/bpf-next/fs/minix/minix.h`
- Purpose: Minix filesystem internal header defining in-memory inode/superblock state, exported helper prototypes, version constants, and bitmap bitops.
- Important symbols:
  - `struct minix_inode_info`: embeds V1/V2 block pointer unions, metadata buffer tracking, and `struct inode`.
  - `struct minix_sb_info`: cached superblock fields, bitmap buffer arrays, mount state, and version.
  - `INODE_VERSION(inode)`, `MINIX_V1/V2/V3`, `minix_sb()`, `minix_i()`, `minix_blocks_needed()`.
  - Function prototypes for inode, block, directory, fsync, and truncate operations.
- Dependencies/integration:
  - Pulls in `<linux/minix_fs.h>` for on-disk Minix structs and VFS/pagecache headers for integration types.
  - Serves as the contract between `inode.c`, `namei.c`, block-tree files, and other Minix sources not shown.
- Configuration details:
  - Bitmap helpers switch implementation based on `CONFIG_MINIX_FS_NATIVE_ENDIAN` and `CONFIG_MINIX_FS_BIG_ENDIAN_16BIT_INDEXED`.
  - There is an explicit `#error` for an unsupported byte-order combination.
- Risks/study notes:
  - Endianness handling is compile-time, not dynamic; wrong kernel config would break bitmap interpretation.
  - `mapping_metadata_bhs` presence shows this filesystem tracks metadata buffers separately from pagecache data writes.

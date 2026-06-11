# Research: sources/bpf-next/fs/affs/file.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/affs/file.c`
Purpose: regular-file data-path implementation, including extension-block cache management, block mapping/allocation, address-space ops for FFS and OFS variants, truncate/extend logic, and fsync/open/release. Key symbols: `affs_get_block()`, `affs_get_extblock[_slow]()`, `affs_alloc_extblock()`, `affs_aops`, `affs_aops_ofs`, `affs_truncate()`, `affs_file_fsync()`.
Dependencies: AFFS allocator/bitmap, on-disk header/data formats, mpage/block helpers, direct I/O, and inode-private extension caches/locks. Integration role: main IO engine for AFFS regular files.
Risks: very stateful code around extension caches, preallocation, and OFS chained data blocks; comments mark some locking/cache steps as “unlock cache” placeholders, so lock discipline needs careful reading against caller context. Study notes: OFS has bespoke read/write paths because data blocks contain headers and linked-list pointers; writes clear `FIBF_ARCHIVED` to mimic AmigaOS.

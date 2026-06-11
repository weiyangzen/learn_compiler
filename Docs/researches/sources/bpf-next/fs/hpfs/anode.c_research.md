# Research: sources/bpf-next/fs/hpfs/anode.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/anode.c`
- Purpose: manipulate HPFS allocation B+ trees for file data and EA storage, including lookup, extension, truncation, and teardown.
- Important symbols: `hpfs_bplus_lookup()`, `hpfs_add_sector_to_btree()`, `hpfs_remove_btree()`, `hpfs_ea_read/write/remove()`, `hpfs_truncate_btree()`, and `hpfs_remove_fnode()`.
- Dependencies: anode/fnode mapping from `map.c`, sector allocation/freeing from `alloc.c`, and on-disk B+ tree structures/macros from `hpfs.h`.
- Integration role: central extent-management layer used by regular file writes, truncation, EA large-value storage, and inode deletion.
- Risks/study notes: tree modification code is intricate and largely iterative to avoid recursion. It relies on `hpfs_stop_cycles()` when checks are enabled. Error handling during node splits allocates and frees multiple anodes/sectors, so partial-failure behavior deserves close review.

# Research: sources/bpf-next/fs/ntfs/index.h

Source group: `group-003631-5264ad7f2529`
Grouped report: `Docs/researches/groups/group-003631-5264ad7f2529_research.md`

## `sources/bpf-next/fs/ntfs/index.h`
- Purpose: public index API and the in-memory traversal/update context definition.
- Important symbols: `VCN_INDEX_ROOT_PARENT`, `MAX_PARENT_VCN`, and `struct ntfs_index_context` with pointers to current entry/root/block, parent position/VCN stacks, block geometry, dirty/writeback flags, and collation metadata.
- Dependencies: `attrib.h`, `mft.h`, and VFS headers for shared types.
- Integration role: this context is the shared state object passed through lookup, insert, remove, sync-write, and iteration code across directory, inode, and index modules.
- Risks: `parent_pos[]`/`parent_vcn[]` stack depth is fixed at 32, so overflow handling depends on call sites using the provided helpers correctly.
- Study notes: `data`/`data_len` point inside `entry`; no copy is made. `is_in_root` determines whether callers are editing an in-memory MFT-resident root or a separately buffered index block.

# Research: sources/bpf-next/fs/jffs2/readinode.c

Source group: `group-003598-08c7815d2328`
Grouped report: `Docs/researches/groups/group-003598-08c7815d2328_research.md`

## `sources/bpf-next/fs/jffs2/readinode.c`
- Purpose: reconstruct in-memory inode state from raw node references by reading dirents/inode nodes, validating CRCs, resolving overlaps by version, and building the final fragment tree.
- Important symbols: `check_node_data()`, `check_tn_node()`, `jffs2_add_tn_to_tree()`, `jffs2_build_inode_fragtree()`, `jffs2_get_inode_nodes()`, `jffs2_do_read_inode_internal()`, `jffs2_do_read_inode()`, `jffs2_do_clear_inode()`.
- Key behavior: separates unchecked-node CRC validation from mount-time scanning; postpones some data CRC checks on write-buffered media to avoid validating nodes later discarded as overlapped; manages special cases for metadata-only nodes, directories without data, symlink target caching, and device/special inodes.
- Dependencies: raw node refs from scan-time structures, RB trees for temporary node ordering and final fragment construction, flash reads, node obsoletion, xattr helpers, inocache state transitions, and VFS inode metadata handling.
- Integration role: this is the inode materialization path between scan-time node discovery (`scan.c`) and runtime file operations (`read.c`, write paths, lookup/readdir elsewhere).
- Risks: overlap resolution is intricate and version-sensitive; incorrect `REF_UNCHECKED` to `REF_PRISTINE/REF_NORMAL` transitions would corrupt accounting; inode state machine coordination via `inocache_lock` and wait queues is easy to break.
- Study notes: follow two phases separately: `jffs2_get_inode_nodes()` gathers/filters raw nodes, then `jffs2_build_inode_fragtree()` replays surviving nodes into the actual inode structure.

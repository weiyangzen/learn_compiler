# Research: sources/bpf-next/fs/jffs2/read.c

Source group: `group-003598-08c7815d2328`
Grouped report: `Docs/researches/groups/group-003598-08c7815d2328_research.md`

## `sources/bpf-next/fs/jffs2/read.c`
- Purpose: read file data from flash nodes into RAM, including CRC validation, optional decompression, hole filling, and fragment-range assembly.
- Important symbols: `jffs2_read_dnode()` and `jffs2_read_inode_range()`.
- Key behavior: validates inode-node header CRC and payload CRC before use; handles the historical `JFFS2_COMPR_ZERO` `csize/dsize` swap bug; supports whole-node direct reads for uncompressed data and allocates staging buffers for partial/compressed reads.
- Dependencies: `jffs2_flash_read()`, compression API (`jffs2_decompress()`), fragment tree lookup (`jffs2_lookup_node_frag`, `frag_next`), and raw inode structures from `nodelist.h`.
- Integration role: this is the data-plane read path used after `readinode.c` has built an inode’s fragment tree.
- Risks: partial-node reads may allocate both compressed and decompressed buffers; any CRC failure returns zero-filled output only for the current read segment, which limits corruption spread but can mask localized flash issues at the VFS layer.
- Study notes: compare the four read cases in `jffs2_read_dnode()` and note the explicit comment that a single physical node may be read twice when represented by multiple frags.

# Research: sources/bpf-next/fs/minix/itree_v2.c

Source group: `group-003605-2190d3fc789b`
Grouped report: `Docs/researches/groups/group-003605-2190d3fc789b_research.md`

## `sources/bpf-next/fs/minix/itree_v2.c`
- Purpose: Minix V2/V3-style specialization of the shared indirect-tree code with larger block pointers and triple indirection.
- Important symbols/configuration:
  - `enum { DIRECT = 7, DEPTH = 4 }`: adds triple-indirect support.
  - `typedef u32 block_t`: 32-bit host-order block numbers.
  - `INDIRCOUNT(sb)` derives the number of pointers per indirect block from `s_blocksize_bits`.
  - `block_to_path()` maps logical blocks through direct/single/double/triple indirect levels using runtime block size.
  - Exports `V2_minix_get_block()`, `V2_minix_truncate()`, `V2_minix_blocks()`.
- Dependencies/integration:
  - Same include-based relationship with `itree_common.c` as V1, but supports variable block sizes.
  - Used by `inode.c` for all non-V1 inodes.
- Risks/limits:
  - Larger mapping space than V1, but still bounded by `s_maxbytes`; `block_to_path()` returns 0 if the logical block exceeds that bound.
  - Integer expressions for triple-indirect indexing depend on `INDIRCOUNT(sb)` being consistent with on-disk layout.
- Study notes:
  - V2 and V3 share this block-tree machinery; version split in `inode.c` is mostly about inode/superblock formats.

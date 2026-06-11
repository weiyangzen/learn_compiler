# Research: sources/bpf-next/fs/minix/itree_v1.c

Source group: `group-003605-2190d3fc789b`
Grouped report: `Docs/researches/groups/group-003605-2190d3fc789b_research.md`

## `sources/bpf-next/fs/minix/itree_v1.c`
- Purpose: Minix V1 specialization of the shared indirect-tree code.
- Important symbols/configuration:
  - `enum { DEPTH = 3, DIRECT = 7 }`: V1 supports 7 direct blocks plus single and double indirect, but no triple indirect.
  - `typedef u16 block_t`: on-disk block numbers are 16-bit host-order values here.
  - `block_to_path()` maps a logical block to direct/single/double-indirect offsets; it rejects negative blocks and blocks beyond `s_maxbytes`.
  - Exports `V1_minix_get_block()`, `V1_minix_truncate()`, `V1_minix_blocks()` as wrappers over common code.
- Dependencies/integration:
  - Includes `itree_common.c` after defining the required version-specific primitives/macros.
  - Uses fixed `BLOCK_SIZE` assumptions in `block_to_path()`.
- Risks/limits:
  - Addressability is tightly constrained by 16-bit block numbers and double-indirect depth.
  - `block_to_path()` hardcodes 512 entries per indirect block, matching 1 KiB block / 2-byte pointers.
- Study notes:
  - This file is mostly a parameterization layer; the real logic lives in `itree_common.c`.

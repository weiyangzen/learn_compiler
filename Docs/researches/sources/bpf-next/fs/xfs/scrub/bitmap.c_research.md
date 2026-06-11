# Research: sources/bpf-next/fs/xfs/scrub/bitmap.c

Source group: `group-003693-60bb3fdb445b`
Grouped report: `Docs/researches/groups/group-003693-60bb3fdb445b_research.md`

## `sources/bpf-next/fs/xfs/scrub/bitmap.c`

Purpose: Implements sparse interval-based bitmaps for 64-bit and 32-bit coordinate spaces, backed by Linux interval trees over rbtrees.

Important symbols/configuration:
- `struct xbitmap64_node` / `xbitmap32_node` represent inclusive `[start,last]` set-bit runs.
- `INTERVAL_TREE_DEFINE` generates interval-tree primitives used for overlap/adjacency searches.
- Core operations: `*_init`, `*_destroy`, `*_set`, `*_clear`, `*_disunion`, `*_hweight`, `*_walk`, `*_empty`, `*_test`.
- `xbitmap32_count_set_regions` counts extent runs in 32-bit bitmaps.

Dependencies/integration:
- Uses kernel RB tree and interval tree support.
- Underpins typed wrappers like `xagino_bitmap` and likely AG/fsblock bitmap wrappers elsewhere in scrub repair.

Risks:
- Range arithmetic uses inclusive end (`last = start + len - 1`); callers must avoid zero-length misuse and overflow.
- `*_set` first clears overlap, then merges adjacent intervals; correctness depends on interval-tree lookup returning overlapping/adjacent extents as expected.
- `*_walk` forbids mutation during iteration by contract.

Study notes:
- These are sparse bitmaps optimized for metadata-repair extent sets, not dense bit arrays.
- `disunion` is the key “bitmap &= ~sub” primitive used throughout repair code to isolate stale metadata blocks.

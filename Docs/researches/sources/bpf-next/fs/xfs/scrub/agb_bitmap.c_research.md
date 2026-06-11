# Research: sources/bpf-next/fs/xfs/scrub/agb_bitmap.c

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/scrub/agb_bitmap.c`
Purpose: scrub helper for marking AG btree blocks in a typed agblock bitmap, either by visiting the entire tree or by capturing the current cursor path.

Important symbols/configuration:
- `xagb_bitmap_visit_btblock` extracts the current buffer for a btree level, converts daddr to fsblock then AG block, and marks it in the bitmap.
- `xagb_bitmap_set_btblocks` uses generic `xfs_btree_visit_blocks(..., XFS_BTREE_VISIT_ALL, ...)` to mark all per-AG btree blocks.
- `xagb_bitmap_set_btcur_path` records only the current leaf-to-root path while cursor pointers remain at the first slot.

Dependencies/integration:
- Depends on generic btree cursor/block access and on `xagb_bitmap_set` from the typed bitmap wrapper.
- Intended for scrub/repair workflows that need a precise map of AG-resident metadata blocks.

Risks:
- AG-only logic: it converts through `XFS_FSB_TO_AGBNO`, so it is unsuitable for RT-group metadata.
- `xagb_bitmap_set_btcur_path` relies on left-to-right traversal semantics and `ptr == 1` invariants documented in the comment.

Study notes:
- The long comment is essential: this file optimizes block discovery by exploiting btree walk ordering instead of maintaining separate “visited” state.
- This is a scrub-side utility, not a general allocator primitive.

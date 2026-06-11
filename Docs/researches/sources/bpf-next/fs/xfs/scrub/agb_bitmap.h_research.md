# Research: sources/bpf-next/fs/xfs/scrub/agb_bitmap.h

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/scrub/agb_bitmap.h`
Purpose: typed wrapper around `xbitmap32` for AG block bitmaps, plus scrub helpers for btree block marking.

Important symbols/configuration:
- `struct xagb_bitmap` wraps `struct xbitmap32`.
- Inline helpers provide init/destroy/set/clear/test/disunion/hweight/empty/walk/count APIs with `xfs_agblock_t` typing.
- Declares `xagb_bitmap_set_btblocks` and `xagb_bitmap_set_btcur_path`.

Dependencies/integration:
- Sits in scrub code and depends on generic `xbitmap32` plus btree cursor helpers for block-marking extensions.

Risks:
- Type safety is shallow: underneath, storage is still a generic 32-bit bitmap, so callers must ensure AG block semantics.
- As with the `.c` file, this abstraction is AG-specific and not applicable to RT groups without a parallel type.

Study notes:
- This header is mostly ergonomic glue, giving scrub code a typed bitmap interface instead of raw `xbitmap32` calls.

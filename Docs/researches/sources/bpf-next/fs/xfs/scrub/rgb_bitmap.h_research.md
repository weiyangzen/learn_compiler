# Research: sources/bpf-next/fs/xfs/scrub/rgb_bitmap.h

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/rgb_bitmap.h`
Purpose: thin type-safe wrapper around `xbitmap32` for realtime-group block ranges (`xfs_rgblock_t`). Symbols are only `struct xrgb_bitmap` plus init/destroy/set/walk helpers; integration is in rt repair code such as `rtrmap_repair.c`; risk is minimal, but semantics inherit entirely from `xbitmap32`.

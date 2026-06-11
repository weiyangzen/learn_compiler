# Research: sources/bpf-next/fs/xfs/scrub/rtb_bitmap.h

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/rtb_bitmap.h`
Purpose: thin type-safe wrapper around `xbitmap64` for realtime block ranges (`xfs_rtblock_t`). Exposes only init/destroy/set/walk around `struct xrtb_bitmap`; integration is for rt-volume bitmap users, with little independent logic to study.

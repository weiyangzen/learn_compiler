# Research: sources/bpf-next/fs/xfs/scrub/rtbitmap.h

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/rtbitmap.h`
Purpose: defines the realtime bitmap scrub/repair context `struct xchk_rtbitmap` and repair-time sizing helpers. Important configuration is the flexible `words[]` buffer, `resblks`, staging fields under `CONFIG_XFS_ONLINE_REPAIR`, and `xchk_rtbitmap_wordcnt`, which returns a full fsblock only when repair is possible; study note: this header shows the design split between scrub-only state and repair-only staging state.

# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/debugfs.h

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/debugfs.h`
Small interface header exposing `wl18xx_debugfs_add_files()`. Its integration role is to let `main.c` attach wl18xx-specific debugfs entries through the common `wlcore_ops.debugfs_init` hook. Study note: the real behavior lives entirely in `debugfs.c`; this header just avoids cross-unit coupling.

# Research: sources/bpf-next/drivers/video/fbdev/macmodes.c

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/macmodes.c`
Purpose: library of classic MacOS video timings plus conversion helpers between Mac-specific `vmode/cmode` IDs and `fb_var_screeninfo`. Important symbols: `mac_modedb[]`, `mac_modes[]`, `mac_monitors[]`, `mac_vmode_to_var()`, `mac_var_to_vmode()`, `mac_map_monitor_sense()`, `mac_find_mode()`. Dependencies/integration: depends on fbdev mode APIs and constants from `macmodes.h`; exports helpers for Mac-oriented framebuffer drivers and PowerMac setup paths. Risks/study notes: ordering of `mac_modedb[]` and `mac_modes[]` is semantically significant, interlaced entries are stubbed out under `#if 0`, and `mac_var_to_vmode()` chooses nearest larger mode with matching vmode class rather than exact timing equivalence.

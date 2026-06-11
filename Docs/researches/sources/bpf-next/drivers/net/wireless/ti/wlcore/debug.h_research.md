# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/debug.h

Source group: `group-002916-c491d8aaa3aa`
Grouped report: `Docs/researches/groups/group-002916-c491d8aaa3aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/debug.h`
- Purpose: centralized logging and debug-mask definitions for wlcore.
- Important symbols: `DEBUG_*` bitmask categories, global `wl12xx_debug_level`, and helper macros `wl1271_error`, `wl1271_warning`, `wl1271_info`, `wl1271_debug`, `wl1271_dump`, `wl1271_dump_ascii`.
- Integration role: all visible `.c` files use these macros for tracepoints, error reporting, and bounded hex dumps. Categories like `DEBUG_CMD`, `DEBUG_EVENT`, `DEBUG_IO`, `DEBUG_AP`, and `DEBUG_SCAN` mirror major driver subsystems.
- Dependencies: uses kernel printk/dynamic-debug infrastructure; `wl1271_debug()` switches implementation based on `CONFIG_DYNAMIC_DEBUG`.
- Risks: debug output volume can be large; dumps are truncated to `DEBUG_DUMP_LIMIT` but may still expose keying/firmware state when `DEBUG_CRYPT` is enabled.
- Study notes: the debug categories are a useful map of subsystem boundaries in the rest of wlcore.

# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/hw_ops.h

Source group: `group-002916-c491d8aaa3aa`
Grouped report: `Docs/researches/groups/group-002916-c491d8aaa3aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/hw_ops.h`
- Purpose: wraps optional or mandatory chip-specific operations behind inline helpers, normalizing access to `wl->ops`.
- Important symbols: wrappers for TX block accounting, RX alignment/length parsing, VIF init, firmware-status conversion, AP/STA rate-mask helpers, checksum handling, key programming, BA/radar/DFS/smart-config operations, debugfs init, address conversion, and more.
- Integration role: visible code uses these helpers to keep generic wlcore code chip-agnostic, for example `wlcore_hw_sta_get_ap_rate_mask()` and `wlcore_hw_ap_get_mimo_wide_rate_mask()` in command/init paths, `wlcore_debugfs_init()` in debugfs init, and `wlcore_hw_ap_sleep()` / `wlcore_hw_init_vif()` during initialization.
- Dependency model: some ops are mandatory and enforce `BUG_ON` if missing; others are optional and return defaults such as `0`, `false`, or `-EINVAL`.
- Risks: correctness depends on each chip backend filling `wl->ops` consistently; `BUG_ON` makes missing mandatory ops fatal rather than recoverable.
- Study notes: this file is the boundary between generic wlcore and wl12xx/wl18xx backends; reading which wrappers are mandatory is a quick way to see hardware variation points.

# Research: sources/bpf-next/include/linux/mfd/wm831x/watchdog.h

Source group: `group-003782-607965c07fc6`
Grouped report: `Docs/researches/groups/group-003782-607965c07fc6_research.md`

## `sources/bpf-next/include/linux/mfd/wm831x/watchdog.h`
- Purpose: watchdog register bit definitions for WM831x.
- Important symbols: enable/debug/reset/sleep bits (`WM831X_WDOG_ENA`, `WM831X_WDOG_DEBUG`, `WM831X_WDOG_RST_SRC`, `WM831X_WDOG_SLPENA`, `WM831X_WDOG_RESET`) and encoded fields for secondary action, primary action, and timeout (`WM831X_WDOG_SECACT_MASK`, `WM831X_WDOG_PRIMACT_MASK`, `WM831X_WDOG_TO_MASK`).
- Important configuration: the single visible watchdog register (`R16388`) packs both policy and control, matching the higher-level watchdog pdata enum in `pdata.h`.
- Dependencies/integration: consumed by the watchdog driver and by board-level configuration that selects interrupt/reset/wake semantics.
- Risks: `WM831X_WDOG_RESET` is a control bit distinct from action fields, so code must distinguish immediate reset requests from timeout behavior programming; no symbolic timeout/action enumerants are provided here.
- Study notes: when pairing with `wm831x_watchdog_pdata`, the mapping from enum values to `PRIMACT`/`SECACT` bit patterns must be supplied in implementation code, not this header.

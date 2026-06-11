# Research: sources/bpf-next/drivers/watchdog/wm831x_wdt.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/watchdog/wm831x_wdt.c`
- Purpose: watchdog driver for WM831x PMICs using the watchdog core and secure register unlock/lock sequences.
- Important symbols/config: `struct wm831x_wdt_drvdata`, discrete timeout table `wm831x_wdt_cfgs[]`, start/stop/ping/set_timeout ops, platform-data-based action configuration in probe.
- Dependencies/integration: depends on WM831x MFD core APIs (`wm831x_reg_*`, `wm831x_set_bits`), watchdog core helpers (`watchdog_set_nowayout`, `watchdog_set_drvdata`), and parent platform data for policy bits.
- Risks: timeout support is limited to enumerated table entries; ping requires `WM831X_WDOG_RST_SRC` capability; probe rewrites watchdog action fields if platform data is present.
- Study notes: configuration is register-value-driven rather than arithmetic; driver-local mutex protects multi-step unlock/write/lock transactions.

# Research: sources/bpf-next/drivers/watchdog/wm8350_wdt.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/watchdog/wm8350_wdt.c`
- Purpose: watchdog core driver for WM8350 PMICs with very small timeout set and shared static device instance.
- Important symbols/config: `wm8350_wdt_cfgs[]` supports only 1/2/4 seconds, global `wm8350_wdt` object, global `wdt_mutex`, start/stop/ping/set_timeout ops on `WM8350_SYSTEM_CONTROL_2`.
- Dependencies/integration: uses WM8350 core register APIs, platform device parent data, and `devm_watchdog_register_device()`.
- Risks: static global watchdog device means the driver assumes one active instance; timeout range is tiny; ping rewrites the same register value rather than dedicated kick semantics.
- Study notes: much simpler than WM831x; focus on register masking (`WM8350_WDOG_TO_MASK`, `WM8350_WDOG_MODE_MASK`) and shared-object implications.

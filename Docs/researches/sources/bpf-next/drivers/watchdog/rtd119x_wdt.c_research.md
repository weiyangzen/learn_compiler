# Research: sources/bpf-next/drivers/watchdog/rtd119x_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/rtd119x_wdt.c`
- Purpose/integration: simple watchdog-core driver for Realtek RTD129x/RTD119x style hardware using clock-scaled overflow count and explicit enable/disable keys.
- Key symbols/config: `TCWCR` low byte carries enable magic (`0xff` enable, `0xa5` disable); `set_timeout()` writes `seconds * clk_rate` into overflow register `TCWOV`; probe clears/presets timer and registers a builtin platform driver.
- Risks/study notes: `watchdog_info.options` is `0`, so capabilities are intentionally minimal; `ping()` both clears and re-enables, which matters if hardware requires re-arming after reload; builtin registration means this is expected early/always-available on matching platforms.

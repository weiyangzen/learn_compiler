# Research: sources/bpf-next/drivers/watchdog/cadence_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/cadence_wdt.c`
- Purpose: Cadence/Xilinx MMIO watchdog driver that programs prescaler/counter registers, supports either reset-on-timeout or IRQ notification, and handles suspend/resume.
- Key symbols/config: `struct cdns_wdt`, params `wdt_timeout` and `nowayout`, `reset-on-timeout` DT boolean, prescaler selection constants, `cdns_wdt_start()` computing `count` from clock rate and timeout.
- Dependencies/integration: needs mapped register resource, input clock via `devm_clk_get_enabled()`, optional IRQ if not reset mode; registers watchdog core ops including `set_timeout`.
- Risks/study notes: driver chooses only `512` or `4096` prescaler based on clock threshold; start rewrites full hardware state each time; `cdns_wdt_stop()` writes a constant key-only value rather than read-modify-write of ZMR, so understanding hardware write semantics matters; suspend disables clock only when watchdog is active.

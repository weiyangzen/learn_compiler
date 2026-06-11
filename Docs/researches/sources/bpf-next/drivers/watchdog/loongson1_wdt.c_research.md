# Research: sources/bpf-next/drivers/watchdog/loongson1_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/loongson1_wdt.c`
- Purpose/integration: Loongson watchdog driver with per-compatible register layout data (`ls1b` vs `ls2k0300`) and normal watchdog-core registration.
- Key symbols/dependencies: `struct ls1x_wdt_pdata` defines timer/set offsets and enable bit; timeout programming writes `clk_rate * min(timeout, max_hw_heartbeat)` and uses `max_hw_heartbeat_ms` so the core can service longer logical timeouts.
- Risks/study notes: There is no explicit bootstatus or already-running detection; restart is immediate by enabling, writing `1` to timer, then triggering `set`; suspend/resume simply stop/start active watchdogs without preserving count state.

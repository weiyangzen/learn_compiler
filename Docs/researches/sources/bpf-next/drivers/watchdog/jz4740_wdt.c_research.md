# Research: sources/bpf-next/drivers/watchdog/jz4740_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/jz4740_wdt.c`
- Purpose/integration: Ingenic JZ47xx watchdog driver using the TCU regmap exported by the parent and a dedicated watchdog clock.
- Key symbols/dependencies: `TCU_REG_WDT_TDR/TCNT/TCER` are accessed through `regmap`; probe forces the watchdog clock to the smallest achievable rate to maximize timeout range and computes `max_timeout = 0xffff / rate`.
- Risks/study notes: Timeout register is only 16-bit, so requested heartbeat is clamped by clock choice; start enables the clock every time and stop disables it, so power/clock sequencing matters; restart is implemented by programming timeout zero and starting, relying on hardware semantics.

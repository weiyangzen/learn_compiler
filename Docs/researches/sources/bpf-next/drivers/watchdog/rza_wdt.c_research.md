# Research: sources/bpf-next/drivers/watchdog/rza_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/rza_wdt.c`
- Purpose/integration: watchdog-core driver for Renesas RZ/A series with two hardware variants distinguished by 3-bit vs 4-bit clock-select behavior from OF match data.
- Key symbols/config: magic write protocol for `WTCSR/WTCNT/WRCSR`; `rza_wdt_calc_timeout()` precomputes counter start value `priv->count`; 3-bit variant exposes `max_hw_heartbeat_ms` because total timeout can be sub-second, 4-bit variant exposes second-based `max_timeout`.
- Risks/study notes: `set_timeout()` restarts the watchdog immediately; restart path hardcodes fastest settings and waits ~20us for reset; timeout computation differs materially between variants, so match data is central to understanding behavior.

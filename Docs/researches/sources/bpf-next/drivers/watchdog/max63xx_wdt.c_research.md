# Research: sources/bpf-next/drivers/watchdog/max63xx_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/max63xx_wdt.c`
- Purpose/integration: Platform/MMIO watchdog driver for Maxim MAX63xx supervisor chips with small discrete timeout tables and optional no-initial-delay selection.
- Key symbols/dependencies: Timeout choice comes from per-chip tables (`max6369_table`, `max6371_table`, `max6373_table`) via `max63xx_select_timeout()`; the MMIO byte contains `WDSET` and edge-triggered `WDI`, abstracted through `ping`/`set` callbacks.
- Risks/study notes: Exposed timeout is table-based and can only approximate the `heartbeat` module parameter; comments explicitly note actual hardware timing may be 2x-3x nominal; driver has no `.set_timeout` op, so timeout is fixed at probe-selected table entry.

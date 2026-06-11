# Research: sources/bpf-next/drivers/watchdog/ib700wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/ib700wdt.c`
- Purpose: Legacy IB700 SBC watchdog misc-device driver using two fixed I/O ports for start and stop control.
- Key symbols/config: params `timeout`, `nowayout`; `ibwdt_ping()` maps timeout seconds into a 4-bit hardware level via `15 - ((timeout + 1) / 2)`; close magic `'V'` controls whether stop is allowed.
- Dependencies/integration: synthetic platform device plus platform driver probe that merely claims I/O regions and registers `/dev/watchdog`; no watchdog-core integration.
- Risks/study notes: timeout granularity is coarse and limited to `0..30s`; driver keeps global singleton state and open flag; start is implicit on open/write, and shutdown handler always disables the watchdog.

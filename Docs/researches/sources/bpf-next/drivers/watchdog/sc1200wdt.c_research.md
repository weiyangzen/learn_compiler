# Research: sources/bpf-next/drivers/watchdog/sc1200wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/sc1200wdt.c`
- Purpose/integration: miscdevice watchdog for National Semiconductor PC87307/PC97307 power-management block, optionally via ISA PnP.
- Key symbols/config: indirect PM index/data registers `PMIR/PMDR`; `WDTO` stores timeout in minutes, `WDCF` configures which external IRQ activity also asserts WDO; `sc1200wdt_probe()` heuristically checks `PMC3` low nibble for `0x0e`.
- Risks/study notes: timeout API is seconds but hardware granularity is minutes; driver supports both manually supplied `io` and PnP-discovered I/O ports; probe heuristic can fail if certain peripherals are disabled, as the comment warns.

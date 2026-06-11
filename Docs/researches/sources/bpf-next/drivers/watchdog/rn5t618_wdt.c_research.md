# Research: sources/bpf-next/drivers/watchdog/rn5t618_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/rn5t618_wdt.c`
- Purpose/integration: watchdog-core driver for the RN5T618 PMIC, using regmap operations on the parent MFD device.
- Key symbols/config: `rn5t618_wdt_map[]` maps four hardware timeout encodings to 1/8/32/128 seconds; `start()` enables repower-on, watchdog, and watchdog interrupt; `ping()` relies on watchdog-register read/write side effect and clears pending IRQ status.
- Risks/study notes: requested timeout is rounded up to the next supported discrete bucket; bootstatus is inferred from `RN5T618_POFFHIS` power-off history, with `VINDET` taking precedence over watchdog reset flag.

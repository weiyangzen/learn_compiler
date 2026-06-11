# Research: sources/bpf-next/drivers/watchdog/sc520_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/sc520_wdt.c`
- Purpose/integration: miscdevice watchdog for AMD Elan SC520 using memory-mapped control register and a kernel timer to keep a short hardware timeout alive.
- Key symbols/config: hardware must be unlocked with a fixed write sequence before config changes; driver programs `WDT_EXP_SEL_04` (~2s) and refreshes every `HZ/4+1`; userspace heartbeat only updates `next_heartbeat`.
- Risks/study notes: timer-driven design means hardware timeout is decoupled from userspace timeout parameter; direct `ioremap()` of fixed `MMCR_BASE + OFFS_WDTMRCTL` assumes platform default mapping; stop is possible unless `nowayout`.

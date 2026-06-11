# Research: sources/bpf-next/drivers/watchdog/digicolor_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/digicolor_wdt.c`
- Purpose: Conexant Digicolor watchdog using a timer block where watchdog mode is enabled through control bits and count register programming.
- Key symbols/config: `dc_wdt_set()` writes control-count-control sequence under spinlock, module param `timeout`, register offsets `TIMER_A_CONTROL`/`COUNT`, restart writes count `1` then delays.
- Dependencies/integration: needs MMIO resource and a clock; global static `watchdog_device dc_wdt_wdd` is reused across probe instances, implying practical single-instance assumption.
- Risks/study notes: `max_timeout` is computed from current clock rate and `U32_MAX`; stop just zeros control without locking; use of a static global watchdog device would be problematic for multiple devices.

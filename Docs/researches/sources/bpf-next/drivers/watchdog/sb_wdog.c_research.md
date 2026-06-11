# Research: sources/bpf-next/drivers/watchdog/sb_wdog.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/sb_wdog.c`
- Purpose/integration: legacy miscdevice watchdog for SiByte SB1 using the second of two hardware watchdogs, with optional reuse of the first watchdog for kernel purposes via shared IRQ behavior.
- Key symbols/config: watchdog count is 23-bit microseconds; `sbwdog_set()` writes initial count, `sbwdog_pet()` sets reload bit; reboot notifier disables both kernel and user watchdogs on `SYS_DOWN/HALT`; IRQ handler either warns userspace watchdog or auto-pets kernel watchdog.
- Risks/study notes: hardcoded IO/IRQ addresses come from SoC headers, not discovery; timeout max is only about 8.3s; direct `__raw_*` accesses and global addresses make this highly platform-specific and non-portable.

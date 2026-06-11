# Research: sources/bpf-next/drivers/watchdog/sch311x_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/sch311x_wdt.c`
- Purpose/integration: miscdevice watchdog for SMSC SCH311x Super-I/O chips, discovered by scanning common Super-I/O config ports and then exposed through a synthetic platform device/driver pair.
- Key symbols/config: `sch311x_detect()` checks device IDs `0x7c/0x7d/0x7f`, selects logical device `0x0a`, and records runtime register base; timeout can be seconds or rounded-up minutes depending on magnitude; watchdog is enabled by repurposing `GP60` pins for WDT function.
- Risks/study notes: global singleton state and runtime-port reservations mean only one device is supported; bootstatus is derived from `WDT_CTRL` status bit; driver bypasses watchdog core entirely and retains legacy miscdevice semantics.

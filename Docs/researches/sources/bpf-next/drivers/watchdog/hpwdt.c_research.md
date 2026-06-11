# Research: sources/bpf-next/drivers/watchdog/hpwdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/hpwdt.c`
- Purpose: HPE iLO2+ PCI watchdog driver with optional NMI-based pretimeout handling, crash-kernel transition behavior, and direct MMIO timer programming.
- Key symbols/config: params `soft_margin`/`timeout`, `nowayout`, `pretimeout`, `kdumptimeout`; MMIO offsets `0x6e/0x70/0x72`; `SECS_TO_TICKS()` conversion, fixed pretimeout `9s`, NMI handler `hpwdt_pretimeout()` when enabled.
- Dependencies/integration: PCI driver over specific iLO devices, optional `CONFIG_HPWDT_NMI_DECODING`; probe maps BAR1, inspects whether timer is already running, registers watchdog core device with restart-like behavior handled by hardware/NMI rather than explicit restart op.
- Risks/study notes: global register pointers make this effectively single-instance; pretimeout is rounded/forced to 9 seconds; kdump mode can disable or extend watchdog during panic path; NMI path mutates watchdog state very late, so this file is tightly coupled to crash/reboot sequencing.

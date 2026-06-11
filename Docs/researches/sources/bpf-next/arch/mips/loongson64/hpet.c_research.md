# Research: sources/bpf-next/arch/mips/loongson64/hpet.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/hpet.c`
Purpose: HPET clockevent/clocksource driver for RS780-class systems. It directly configures SMBUS/HPET MMIO registers, implements periodic/oneshot/shutdown callbacks, registers a per-CPU `clock_event_device`, and exposes a 32-bit HPET clocksource with suspend/resume hooks. Risk is explicitly high: Kconfig marks it broken, and the file itself notes dangerous pre-PCI-init setup hacks.

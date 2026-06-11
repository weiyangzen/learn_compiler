# Research: sources/bpf-next/arch/mips/loongson64/smp.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/smp.c`
Purpose: SMP, IPI, secondary boot, and hotplug support for Loongson-3 systems. It supports both CSR-based and legacy mailbox/IPI hardware, builds logical/physical CPU maps, starts secondaries by writing mailbox startup args, handles SMP IPIs, and contains multiple `play_dead` implementations plus clock gating for CPU hotplug. Risk is very high: this file encodes hardware mailboxes, uncached hotplug loops, firmware-visible boot mailboxes, and per-revision behavior.

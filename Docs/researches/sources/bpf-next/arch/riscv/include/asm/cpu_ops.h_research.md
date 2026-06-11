# Research: sources/bpf-next/arch/riscv/include/asm/cpu_ops.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/cpu_ops.h`
Declares the architecture CPU hotplug/boot callback interface `struct cpu_operations`, current ops pointers, and `cpu_set_ops()`. Integration is SMP boot/hotplug; study notes are that `cpu_stop` must not fail and is only compiled with `CONFIG_HOTPLUG_CPU`.

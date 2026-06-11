# Research: sources/bpf-next/arch/riscv/include/asm/cpuidle.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/cpuidle.h`
Defines `cpu_do_idle()` as `mb()` plus `wait_for_interrupt()`. The explicit barrier is the main integration detail: idle entry must complete prior IO/MEM accesses before WFI.

# Research: sources/bpf-next/arch/mips/loongson2ef/common/pm.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/pm.c`
Purpose: common suspend plumbing for Loongson2EF. It snapshots and masks MIPS, i8259, and Bonito interrupt state in `arch_suspend_disable_irqs()`/`arch_suspend_enable_irqs()`, provides weak wakeup hooks, and implements wait-mode suspend in `loongson_suspend_enter()` by clearing chipcfg bits and polling `wakeup_loongson()`. Risk: suspend correctness depends on board overrides and direct MMIO/MSR semantics, with little abstraction.

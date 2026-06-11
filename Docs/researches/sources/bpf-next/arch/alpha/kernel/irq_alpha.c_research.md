# Research: sources/bpf-next/arch/alpha/kernel/irq_alpha.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/irq_alpha.c`
Purpose: Alpha interrupt exception entry, RTC/machine-check/device/perf demultiplexing, and common IRQ initialization.
Important symbols: `do_entInt`, `perf_irq`, `common_init_isa_dma`, `init_IRQ`, `process_mcheck_info`, `init_rtc_irq`.
Dependencies/integration: dispatches through `alpha_mv` machine vector hooks for machine checks and device interrupts; integrates with ptrace/audit register state through `set_irq_regs`.
Risks/study notes: interrupts are forcibly disabled on entry with no matching enable in this path due to PALcode/hardware issues noted in comments; performance IRQ handling is intentionally overridable by assigning `perf_irq`.

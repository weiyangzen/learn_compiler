# Research: sources/bpf-next/arch/arm64/include/asm/suspend.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/suspend.h`
Purpose: CPU suspend/hibernate state-layout contract. It defines `cpu_suspend_ctx`, `sleep_stack_data`, and declarations for suspend/resume/hibernation entry points. Risk: comments explicitly require the layout to stay synchronized with `mm/proc.S`, and the stack-allocated state must outlive the low-level suspend entry.

# Research: sources/bpf-next/arch/arm/mach-s3c/regs-irq.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/regs-irq.h`
- Purpose: wrapper selecting the empty `regs-irq-s3c64xx.h`.
- Dependencies/integration: keeps include sites uniform even though this SoC has no extra local IRQ-register macros here.

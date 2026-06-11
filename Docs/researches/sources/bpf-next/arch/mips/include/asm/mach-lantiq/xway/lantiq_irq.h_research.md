# Research: sources/bpf-next/arch/mips/include/asm/mach-lantiq/xway/lantiq_irq.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/xway/lantiq_irq.h`
Purpose: raw XWAY interrupt-number layout. It defines IM0-IM4 bases, `LTQ_DMA_CH0_INT`, and `MAX_IM`, integrating XWAY interrupt controller hardware with Linux IRQ numbering. Risks/study: like Falcon, this is numbering-only and assumes higher layers know controller semantics.

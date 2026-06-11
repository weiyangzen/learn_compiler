# Research: sources/bpf-next/arch/mips/include/asm/mach-lantiq/falcon/falcon_irq.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/falcon/falcon_irq.h`
Purpose: raw Falcon interrupt-number layout. It defines IM block bases, offset math, `INT_NUM_EXTRA_START`, and `MAX_IM`, integrating Falcon’s multi-IM interrupt controller with higher-level IRQ code. Risks/study: numbering starts at `8`, reserving the first MIPS CPU IRQ slots.

# Research: sources/bpf-next/arch/mips/include/asm/mach-lantiq/lantiq.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/lantiq.h`
Purpose: common Lantiq register-access, IRQ, clock, boot-source, and resource-range definitions. It exports `ltq_r32`/`ltq_w32`, EBU helpers, irq mask/unmask APIs, clock getters, and SoC query hooks, integrating many Lantiq machine ports under one common ABI. Risks/study: `ltq_ebu_membase` and `ebu_lock` are global shared state, so lock discipline matters.

# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_reset.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_reset.h`
Purpose: reset-control API for major BCM63xx cores. `enum bcm63xx_core_reset` names resettable blocks and `bcm63xx_core_set_reset()` is the integration point likely backed by `PERF_SOFTRESET_*` bits from `bcm63xx_regs.h`. Risks/study: not every enum member exists on every SoC, so implementation must map unsupported resets safely.

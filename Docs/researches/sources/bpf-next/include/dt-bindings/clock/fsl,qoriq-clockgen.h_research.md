# Research: sources/bpf-next/include/dt-bindings/clock/fsl,qoriq-clockgen.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/fsl,qoriq-clockgen.h`
Purpose: simple QorIQ clock generator binding constants. Important symbols: `QORIQ_CLK_SYSCLK`, `CMUX`, `HWACCEL`, `FMAN`, `PLATFORM_PLL`, `CORECLK`, plus helper macro `QORIQ_CLK_PLL_DIV(x)`. Dependencies/integration: used by QorIQ clockgen DTS and driver code to decode clock specifiers and PLL divider channels. Risks/study notes: `QORIQ_CLK_PLL_DIV(x)` is part of the ABI encoding, so callers pass computed values rather than only named constants.

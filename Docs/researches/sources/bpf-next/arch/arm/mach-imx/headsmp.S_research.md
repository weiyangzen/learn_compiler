# Research: sources/bpf-next/arch/arm/mach-imx/headsmp.S

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/headsmp.S`
- Purpose: ARMv7 secondary startup shim for i.MX SMP systems, including diagnostic-register restore for non-A7 cores.
- Important symbols: `v7_secondary_startup`, `set_diag_reg` macro, literal `g_diag_reg` offset.
- Dependencies/integration/risk: skips diagnostic restore on Cortex-A7 by MIDR check; assembly assumes `g_diag_reg` is populated elsewhere before secondary boot.

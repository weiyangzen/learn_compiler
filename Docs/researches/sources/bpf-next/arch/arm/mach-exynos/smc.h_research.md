# Research: sources/bpf-next/arch/arm/mach-exynos/smc.h

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-exynos/smc.h`
- Purpose: shared SMC ABI definition for Exynos secure monitor calls.
- Important symbols: command IDs like `SMC_CMD_SLEEP`, `SMC_CMD_CPU1BOOT`, `SMC_CMD_C15RESUME`, `SMC_CMD_L2X0*`, register-encoding macros `SMC_REG_ID_SFR_W(addr)`, and op/power-state constants.
- Dependencies/integration/risk: consumed by C and assembly suspend/firmware paths; numeric ABI stability matters because monitor firmware is external and incompatible values would fail silently or catastrophically.

# Research: sources/bpf-next/arch/arm/mach-sa1100/collie.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/collie.c`
- Purpose: Sharp Collie board file: Scoop/LoCoMo devices, battery/charger GPIO lookups, UART modem-control callbacks through LoCoMo, flash partitions/VPP handling, LCD config, and `MACHINE_START`.
- Dependencies/integration: ties together SA11x0 generic helpers, Sharp Scoop/LoCoMo/UCB1x00 subsystems, and board-specific GPIO constants. Risks: UART `get_mctrl()` appears to AND `LOCOMO_GPIO_CTS & LOCOMO_GPIO_DSR` before read, which is suspicious; many subsystems are optional and registration warnings are mostly non-fatal.

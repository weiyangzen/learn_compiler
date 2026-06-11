# Research: sources/bpf-next/arch/arm/mach-omap2/am33xx-restart.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/am33xx-restart.c`
Purpose: restart implementation for AM33xx with an EMU pin erratum workaround. Important symbols: `am33xx_advisory_1_0_36()`, `am33xx_restart()`, `prm_reboot_mode`. Dependencies/integration: touches control-module pinmux registers, stores reboot mode for PRM code, and finally calls `omap_prm_reset_system()`. Risks/study notes: workaround only changes mux mode, not GPIO output state directly; delay is based on electrical assumptions documented in comments.

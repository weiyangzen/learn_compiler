# Research: sources/bpf-next/arch/sh/boards/mach-hp6xx/hp6xx_apm.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-hp6xx/hp6xx_apm.c`
Purpose: BIOS-less APM emulation for HP6x0 handhelds. Important symbols: ADC-derived battery heuristics in `hp6x0_apm_get_power_status()`, button IRQ handler `hp6x0_apm_interrupt()` queuing `APM_USER_SUSPEND`, and `hp6x0_apm_init()` installing `apm_get_power_status`. Dependencies/integration: uses `adc_single()`, board GPIO status (`PGDR_MAIN_BATTERY_OUT`), and APM emulation globals from `linux/apm-emulation.h`. Risks/study: charge and battery-life estimates are deliberately rough constants; there is no filtering/clamping, so bad ADC values could yield nonsensical percentages.

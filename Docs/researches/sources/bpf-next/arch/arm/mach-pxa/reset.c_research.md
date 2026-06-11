# Research: sources/bpf-next/arch/arm/mach-pxa/reset.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/reset.c`
Purpose: restart/reset implementation for mach-pxa, supporting soft restart, GPIO-driven reset, and watchdog-based hard reset. Key symbols/config: `init_gpio_reset()`, `do_gpio_reset()`, `do_hw_reset()`, `reset_gpio`, and `pxa_restart()`. Dependencies/integration: uses GPIO APIs, OS timer watchdog registers, `clear_reset_status()`, and `soft_restart()`; machine descriptors point `.restart` at `pxa_restart`. Risks/study notes: GPIO reset path intentionally falls back to watchdog reset if the platform does not reboot; hard reset loops forever writing `MDREFR_SLFRSH` to avoid a known PXA270 SDRAM hang during watchdog reset.

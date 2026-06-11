# Research: sources/bpf-next/arch/arm/mach-omap2/cm33xx.c

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm33xx.c`
AM33xx/TI81xx CM backend implementing module-enable/disable, module-ready/idle polling, clockdomain force sleep/wakeup, hwsup mode toggling, and clockdomain context save/restore. Important symbols are `_clkctrl_idlest`, `_clktrctrl_write`, `am33xx_cm_wait_module_ready/idle`, `am33xx_clkdm_*`, and the registered `am33xx_cm_ll_data` / `am33xx_clkdm_operations`. Risks/study notes: it reuses OMAP34xx clockstate-mode constants, contains a suspend-specific `CLKDM_STANDBY_FORCE_WAKEUP` quirk for `l4ls`, and only saves the `CLKTRCTRL` state rather than broader module context.

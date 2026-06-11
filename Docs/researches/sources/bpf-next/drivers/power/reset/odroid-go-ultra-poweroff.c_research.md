# Research: sources/bpf-next/drivers/power/reset/odroid-go-ultra-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/odroid-go-ultra-poweroff.c`
Purpose: board-specific power-off sequencing for Odroid Go Ultra’s dual-PMIC design.

Important symbols/config: `odroid_go_ultra_poweroff_prepare()` fetches RK817/RK818 regmaps and sets `DEV_OFF` on RK817 first, then RK818; module init only activates on root compatible `hardkernel,odroid-go-ultra` and creates a synthetic platform device.

Dependencies/integration: I2C device lookup by compatible, MFD regmaps from RK817/RK818, and `SYS_OFF_MODE_POWER_OFF_PREPARE` because register access may sleep.

Risks/study notes: global synthetic `pdev` and board-wide discovery make it singleton-style; it only provides the prepare phase, assuming the PMIC writes themselves finish the shutdown.

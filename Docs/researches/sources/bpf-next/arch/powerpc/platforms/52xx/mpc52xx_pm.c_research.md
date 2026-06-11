# Research: sources/bpf-next/arch/powerpc/platforms/52xx/mpc52xx_pm.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/52xx/mpc52xx_pm.c`
Purpose: generic MPC52xx standby/deep-sleep support shared by boards that provide wakeup preparation callbacks. Important symbols: mapped register globals, `struct mpc52xx_suspend mpc52xx_suspend` callback table, `mpc52xx_set_wakeup_gpio()`, suspend hooks `mpc52xx_pm_prepare/enter/finish`, and exported `mpc52xx_pm_init()`. Dependencies include OF mapping, cached/SRAM assembly helpers from `mpc52xx_sleep.S`, cache flush APIs, and board-provided wakeup policy. Integration role: provides platform suspend ops for `PM_SUSPEND_STANDBY`; board files optionally install prepare/finish callbacks. Risks/study notes: code copies a temporary IRQ handler into a fixed IMMR address range and manipulates HID/MSR/clock gating directly, so it is deeply platform-specific and sensitive to memory layout assumptions.

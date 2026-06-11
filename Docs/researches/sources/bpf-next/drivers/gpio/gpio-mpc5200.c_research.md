# Research: sources/bpf-next/drivers/gpio/gpio-mpc5200.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mpc5200.c`
- Purpose: Two Freescale MPC52xx GPIO drivers in one file: 8 wakeup GPIOs and 32 simple GPIOs, both using shadow registers plus a global spinlock.
- Important symbols/configuration: `struct mpc52xx_gpiochip`; separate helpers for wakeup vs simple blocks; big-endian register access and reversed bit numbering (`7 - gpio` / `31 - gpio`).
- Dependencies/integration: OF platform drivers `mpc5200-gpio-wkup` and `mpc5200-gpio`; SoC-specific register structs come from `<asm/mpc52xx.h>`.
- Risks/study notes: driver exposes the full hardware-width GPIO spaces even though comments say actual available lines depend on board routing; state writes always go through cached shadows to avoid read/modify/write races.

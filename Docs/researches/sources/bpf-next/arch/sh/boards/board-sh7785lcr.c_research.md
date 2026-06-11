# Research: sources/bpf-next/arch/sh/boards/board-sh7785lcr.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/sh/boards/board-sh7785lcr.c`
Board support for SH7785LCR with flash, USB host, SM501 graphics, PCA9564 I2C, heartbeat, custom power-off, and clock/mode-pin handling. Important details are dual I2C resource variants for prototype vs production, SM501 framebuffer init data, board-specific `pm_power_off`, and `extal` setup; dependencies include many subsystems plus direct PLD register access. Integration role is a feature-rich non-DT board file; risks are prototype/production address bifurcation, custom poweroff behavior, and manual SM501 DRAM programming. Study note: machine identity affects I2C resources through `mach_is_sh7785lcr_pt()`.

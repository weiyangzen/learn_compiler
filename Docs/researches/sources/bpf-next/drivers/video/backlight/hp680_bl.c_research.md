# Research: sources/bpf-next/drivers/video/backlight/hp680_bl.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/hp680_bl.c`
HP Jornada 680 backlight driver using SH DAC output plus HD64461 GPIO gating. Core logic is `hp680bl_send_intensity()`, which handles DAC enable/disable and LCDOFF GPIO transitions under a spinlock, while `hp680bl_suspended` forces brightness to zero during PM sleep. Dependencies are SH DAC helpers, HD64461 register access, platform self-registration in `module_init`, and generic backlight callbacks. Risk/study note: state is entirely global (`current_intensity`, `hp680bl_suspended`), so the driver is hard-wired to single-instance board use.

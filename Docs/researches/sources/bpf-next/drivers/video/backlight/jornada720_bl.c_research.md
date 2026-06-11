# Research: sources/bpf-next/drivers/video/backlight/jornada720_bl.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/jornada720_bl.c`
Backlight driver for HP Jornada 700-series devices using SSP commands to an MCU plus direct PPC GPIO for hard on/off. Key routines are `jornada_bl_get_brightness()` and `jornada_bl_update_status()`, which use `GETBRIGHTNESS`, `SETBRIGHTNESS`, `BRIGHTNESSOFF`, `TXDUMMY`, and invert brightness (`255 - value`) due to panel wiring. Dependencies are board SSP helpers/macros from `mach/jornada720.h`, PPC registers from `mach/hardware.h`, and the backlight core. Risks/study notes: timeout/error handling is entirely handshake-based, and brightness inversion is a hardware quirk worth preserving in any refactor.

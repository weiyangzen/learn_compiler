# Research: sources/bpf-next/drivers/auxdisplay/Kconfig

Source group: `group-001051-8b87ff9c4e9b`
Grouped report: `Docs/researches/groups/group-001051-8b87ff9c4e9b_research.md`

## `sources/bpf-next/drivers/auxdisplay/Kconfig`
Purpose: top-level Kconfig menu for auxiliary display drivers, including character LCD, LED/line display, and board-specific display options. Important symbols/config: `AUXDISPLAY`, `CHARLCD`, `HD44780_COMMON`, `HD44780`, `LCD2S`, `PARPORT_PANEL` with many `PANEL_*` knobs, backlight choice symbols, `KS0108`, `LINEDISP`, `IMG_ASCII_LCD`, `HT16K33`, `MAX6959`, `SEG_LED_GPIO`, `ARM_CHARLCD`, and deprecated alias `PANEL`. Dependencies/integration: drives which display objects in `drivers/auxdisplay/Makefile` are built and encodes many cross-selects such as `HD44780_COMMON -> CHARLCD` and `PANEL -> AUXDISPLAY + PARPORT_PANEL`. Risks: the menu tree is deep and highly conditional, so build visibility changes substantially with profile choices; deprecated `PANEL` still maps to the modern path. Study notes: the visible `ARM_CHARLCD` option is narrowly scoped to `PLAT_VERSATILE`, matching the driver file in this subset.

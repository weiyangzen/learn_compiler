# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-sharp-ls037v7dw01.c

Source group: `group-001765-f4012022e965`
Grouped report: `Docs/researches/groups/group-001765-f4012022e965_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sharp-ls037v7dw01.c`
- Purpose: simple platform-panel driver for the Sharp LS037V7DW01, controlled entirely by power and GPIO pins rather than controller command traffic.
- Important symbols: `struct ls037v7dw01_panel` tracks regulator plus five GPIOs (`resb`, `ini`, `mo`, `lr`, `ud`); `ls037v7dw01_mode` defines a 480x640 DPI mode with explicit sync polarity flags.
- Control flow: `prepare()` enables `envdd`; `enable()` waits 50 ms, releases reset, then asserts panel enable; `disable()` drops enable and reset then waits 100 ms; `unprepare()` disables the regulator. `remove()` explicitly calls `drm_panel_disable()` and `drm_panel_unprepare()` after removing the panel.
- Dependencies/integration role: platform driver matched by `sharp,ls037v7dw01`; uses regulator and GPIO consumers and exports a DPI connector mode with bus flags filled in `get_modes()`.
- Risks/study notes: the mode-selection GPIOs (`mo`, `lr`, `ud`) are requested but never programmed after probe, so the driver currently relies on their initial `GPIOD_OUT_LOW` state to select orientation/resolution; the FIXME on clock-edge semantics means the reported bus flags may still be hardware-uncertain.

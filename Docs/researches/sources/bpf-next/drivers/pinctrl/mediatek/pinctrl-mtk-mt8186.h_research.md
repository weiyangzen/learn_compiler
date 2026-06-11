# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8186.h

Source group: `group-003009-3d37970a542c`
Grouped report: `Docs/researches/groups/group-003009-3d37970a542c_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8186.h`

- Purpose: declares `static const struct mtk_pin_desc mtk_pins_mt8186[]`, the MT8186 pin database for the generic MediaTek pinctrl core.
- Important symbols/configuration: same macro pattern as MT8183, but this table is `const` and introduces `DRV_FIXED` entries with `MTK_FUNCTION(0, NULL)` for `GPIO185` through `GPIO196`.
- Dependencies: depends on `pinctrl-paris.h` for descriptor macros and type definitions; consumers must use the exact alternate-function strings defined here.
- Integration role: describes muxing for audio (`I2S`, `PCM`, `TDM`), SPI/spinor, UART/JTAG, USB/IDDIG/VBUS, display (`DSI`, `DPI`), camera clocks, SCP/SSPM/ADSP/CONN subsystems, PWRAP, and SPMI.
- Risks: sparse EINT numbering appears near the fixed tail (`GPIO185+` use EINT IDs `197-208`), so code must not assume pin number equals EINT number. `DRV_FIXED` plus `NULL` function names also means generic enumeration code must tolerate non-muxable placeholder pads.
- Study notes: naming is closer to plain peripheral labels than MT8188/8189, but `dbg_mon_*` strings are lowercase here. This file is a useful midpoint between older flat tables and newer SoCs with more explicit domain encoding.

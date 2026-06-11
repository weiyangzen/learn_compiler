# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8183.h

Source group: `group-003009-3d37970a542c`
Grouped report: `Docs/researches/groups/group-003009-3d37970a542c_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8183.h`

- Purpose: defines `mtk_pins_mt8183[]`, the MT8183 SoC pin-mux/interrupt description table used by the MediaTek pinctrl driver.
- Important symbols/configuration: `MTK_PIN`, `MTK_EINT_FUNCTION`, `MTK_FUNCTION`, and `DRV_GRP4` populate one `struct mtk_pin_desc` per pad. This file uses a non-`const` `static struct mtk_pin_desc` and covers `GPIO0` through `GPIO191`.
- Dependencies: entirely macro-driven from `pinctrl-paris.h`; function-name strings here are the visible ABI between DT/pinctrl users and the driver.
- Integration role: maps each physical pad to GPIO mode plus alternate functions for SPI, I2S/TDM/PCM, UART, modem, JTAG, SD/UFS, display, RF/BPI, power-management, and debug-monitor signals.
- Risks: this is hand-maintained data, so string typos or wrong mux numbers would silently misroute hardware. The tail EINT mappings are visibly non-linear: pins `171-191` map to reordered EINT IDs rather than matching pin numbers, which is easy to break during updates.
- Study notes: unlike newer headers here, every pin stays on `DRV_GRP4` and there are no `DRV_FIXED` placeholder pads. The late-pin EINT remap is the main thing worth double-checking when comparing SoC revisions.

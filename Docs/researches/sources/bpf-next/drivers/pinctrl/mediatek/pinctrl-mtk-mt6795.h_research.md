# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt6795.h

Source group: `group-003007-862eb58f0b76`
Grouped report: `Docs/researches/groups/group-003007-862eb58f0b76_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt6795.h`
- Purpose: Paris-style pin descriptor table for MT6795, defining pins `0..196` and their GPIO/EINT/mux roles.
- Important symbols/configuration: `static const struct mtk_pin_desc mtk_pins_mt6795[]`; drive groups vary across `DRV_GRP0`, `DRV_GRP2`, `DRV_GRP4`, and `DRV_FIXED`. Functional clusters include IRDA, I2S/PCM/MRG audio, SIM, MSDC, BPI/RFIC/BSI, camera clocks/flash, JTAG/DFD, UART, keypad, NAND-style signals, PWRAP, display DPI/DSI, and watchdog/clock enable pins.
- Dependencies: `"pinctrl-paris.h"`.
- Integration role: registers the MT6795 pin namespace and mux capabilities for the common Paris pinctrl core; board code will rely on these exact symbolic function strings for mux selection.
- Risks: some pins intentionally swap mutually exclusive data directions (`SPI_MI` vs `SPI_MO`, `URXD` vs `UTXD`), so accidental edits can silently invert interfaces. Mixed-use display/NAND/UART pins around the `138..153` range are especially easy to misread because the same pads carry very different subsystem roles. `DRV_FIXED` pins suggest special electrical handling that must stay aligned with the actual hardware registers.
- Study notes: this file mixes relatively old MediaTek naming (`MRG_*`, `BPI_BUS*`, `MD_EINT*`) with Paris drive-group encoding, making it a useful bridge between earlier and later SoC styles. Pins `127/128` use `MTK_EINT_FUNCTION(1, ...)`, a visible exception to the otherwise `0`-based EINT bank argument.

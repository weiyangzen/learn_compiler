# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt2712.h

Source group: `group-003007-862eb58f0b76`
Grouped report: `Docs/researches/groups/group-003007-862eb58f0b76_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt2712.h`
- Purpose: declarative pin database for the MT2712 SoC. The file is almost entirely `mtk_pins_mt2712[]`, mapping pin numbers `0..209` to external interrupt capability and alternate mux functions.
- Important symbols/configuration: `static const struct mtk_desc_pin mtk_pins_mt2712[]`; macros `MTK_PIN`, `PINCTRL_PIN`, `MTK_EINT_FUNCTION`, `MTK_FUNCTION`; `NO_EINT_SUPPORT` marks pins without EINT support. Many pins expose rich mux sets for display, NAND/MSDC, GbE, UART, SPI, I2S/TDM/PCM, JTAG/DFD, PCIe wake/reset, and debug monitor signals (`DBG_MON_*`).
- Dependencies: includes `<linux/pinctrl/pinctrl.h>` for pinctrl core pin descriptors and `"pinctrl-mtk-common.h"` for MediaTek pin-description macros/types.
- Integration role: this header feeds the MediaTek pinctrl driver with SoC-specific metadata used to register pins, publish mux options to pinctrl consumers, and connect GPIO/EINT numbering to board DTS selections.
- Risks: this is hand-maintained data with many repeated patterns and symmetric pins, so off-by-one pin IDs, wrong EINT mapping, or swapped alternate functions are easy to introduce and hard to detect from compilation alone. Several pins intentionally reuse functions across mux slots, and many storage/debug pins have `NO_EINT_SUPPORT`, so consumers must not assume uniform GPIO interrupt support.
- Study notes: MT2712 uses `struct mtk_desc_pin` rather than the newer `mtk_pin_desc` style used by later Paris-based SoCs. The table is broad enough to show subsystem clustering: early pins are display/PWM/EINT-heavy, midrange pins cover NAND/MSDC/NOR/Ethernet/UART/I2C, and later pins pivot to audio/TDM/PCIe/control/debug.

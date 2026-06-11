# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8167.h

Source group: `group-003008-06f04fb89565`
Grouped report: `Docs/researches/groups/group-003008-06f04fb89565_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8167.h`
- Purpose: MT8167 pin descriptor table in the older `pinctrl-mtk-common.h` schema. It defines `mtk_pins_mt8167[]` with GPIOs, keypad, display, storage, audio, serial, NAND-style, and debug/test muxes.
- Important symbols/configuration: Uses `PINCTRL_PIN`, `MTK_EINT_FUNCTION`, and `MTK_FUNCTION` with a flat GPIO/EINT numbering scheme through pin `124`. Several pins expose SQI flash signals (`SQICS`, `SQISO`, `SQISI`, `SQIWP`, `SQIRST`, `SQICK`), while others multiplex between DPI, I2S/TDM, UART, JTAG/DFD/UDI, and MSDC.
- Dependencies: Includes `<linux/pinctrl/pinctrl.h>` and `pinctrl-mtk-common.h`. The descriptor type is `struct mtk_desc_pin`, not the newer Paris pin descriptor.
- Integration role: Provides the board- and driver-facing mux catalog for MT8167. Because many pins combine consumer I/O with test/JTAG alternatives, this table is central to validating device-tree pin states and preventing conflicting assignments.
- Risks: Naming consistency is uneven in a few places, including input-only style names like `GPI74` and whitespace in `" TDM_RX_DI"`. Those are probably label issues, but they matter if scripts normalize or compare function names. Numerous pins also overload audio and debug roles, which makes silent board misconfiguration plausible if a wrong mode value is chosen.
- Study notes: Relative to MT8127/MT8135, MT8167 shows stronger emphasis on SQI, 8-channel I2S/TDM, and mixed debug paths (`UDI_*`, `DFD_*`, GPU equivalents) sharing MSDC1 pads. That makes this header particularly relevant for low-level bring-up and factory-test interactions.

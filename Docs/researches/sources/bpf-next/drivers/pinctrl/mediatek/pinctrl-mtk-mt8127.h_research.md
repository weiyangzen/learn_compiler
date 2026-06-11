# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8127.h

Source group: `group-003008-06f04fb89565`
Grouped report: `Docs/researches/groups/group-003008-06f04fb89565_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8127.h`
- Purpose: MT8127 pin descriptor table in the older `pinctrl-mtk-common.h` format. It defines `mtk_pins_mt8127[]` as `struct mtk_desc_pin` entries with package-ball coordinates and SoC tag strings.
- Important symbols/configuration: Uses `PINCTRL_PIN(...)` inside `MTK_PIN(...)`, plus `MTK_EINT_FUNCTION` and `MTK_FUNCTION`. Unlike the newer Paris-style tables, each entry embeds physical pad location strings like `"P22"` and the SoC name `"mt8127"`. This file mixes GPIOs with display/DPI, NAND (`N*`), SD/MMC, camera, HDMI, audio, keypad, and connectivity debug functions.
- Dependencies: Includes `<linux/pinctrl/pinctrl.h>` and `pinctrl-mtk-common.h`. The former supplies the generic pinctrl pin ID wrapper; the latter provides the MediaTek descriptor/macro layer for older drivers.
- Integration role: Supplies both logical mux options and package-pin metadata, which is useful for board bring-up and schematic correlation on older SoCs. The driver can derive GPIO naming, external interrupt mapping, and mux alternatives directly from this array.
- Risks: This older format embeds more human-entered metadata, so coordinate/name mismatches are an added risk beyond mux-number errors. There are also explicit `NO_EINT_SUPPORT` entries for some EINT-labeled pins (`44`, `45`, HDMI pins, etc.), so users cannot infer interrupt capability from the symbolic pin name alone. Some entries use `"GPIxx"` instead of `"GPIOxx"` for display/LVDS-style input-only pads, which downstream assumptions must tolerate.
- Study notes: This file is a good example of MediaTek’s older combined electrical/package description style. It also shows several bidirectional/swap muxes (`SPI_MI`/`SPI_MO`, `AUD_MISO`/`AUD_MOSI`, UART RX/TX swaps) that are easy to misread if only the function names are scanned.

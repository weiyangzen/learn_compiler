# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8135.h

Source group: `group-003008-06f04fb89565`
Grouped report: `Docs/researches/groups/group-003008-06f04fb89565_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8135.h`
- Purpose: MT8135 pin table in the same older `mtk_desc_pin` format, but much larger and more heterogeneous than MT8127. It enumerates storage, display, LVDS/DPI, camera, JTAG/DFD, I2S/PCM, PMIC wrap, and test pins.
- Important symbols/configuration: `mtk_pins_mt8135[]` uses `PINCTRL_PIN`, `MTK_EINT_FUNCTION`, and `MTK_FUNCTION` across 200+ pins. Many entries expose direct `EINTxx` alternate functions in addition to GPIO mode, and a large number of pins also expose factory/test outputs such as `TESTA_OUT*`, `TESTB_OUT*`, `USB_TEST_IO[*]`, and `DBG_MON_*`.
- Dependencies: Depends on `<linux/pinctrl/pinctrl.h>` and `pinctrl-mtk-common.h`. The descriptor layer clearly supports richer mux tables, including null package coordinates on some pins and bracketed signal names like `A_FUNC_DOUT[0]`.
- Integration role: This file is effectively the SoC pad database for an older, very multifunctional MT8135 part. Consumers rely on it for valid mux mode numbering and to understand which pads can be repurposed between storage, display, audio, camera, and test/debug blocks.
- Risks: The sheer table size and the large amount of test-only or manufacturing-only muxing make review difficult. There are many pins whose mode numbers carry semantically distant functions, so copy/paste mistakes would be easy. Some strings contain spacing inconsistencies (`" HDMI_SDATA0"`, `" MRG_CLK"`), which are likely harmless labels but worth remembering if any tooling matches function names literally.
- Study notes: MT8135 stands out for extensive parallel camera/LVDS/DPI wiring and a strong presence of factory/validation hooks. It is a useful contrast point against newer Paris-style headers because everything, including EINT mode exposure, is encoded inline per pin rather than split into separate routing tables.

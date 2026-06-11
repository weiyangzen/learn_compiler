# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt6893.h

Source group: `group-003008-06f04fb89565`
Grouped report: `Docs/researches/groups/group-003008-06f04fb89565_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt6893.h`
- Purpose: MT6893 SoC pinmux table using the `pinctrl-paris.h` descriptor style. The visible content is a single `mtk_pins_mt6893[]` array covering GPIOs `0-226`.
- Important symbols/configuration: `MTK_PIN`, `MTK_FUNCTION`, `MTK_EINT_FUNCTION`, `DRV_GRP4`, and a smaller number of `DRV_GRP2` entries around SIM/JTAG/LVTS pins (`45-50`). Several pins support high-value alternate roles: storage (`MSDC*`, `UFS_*`), audio (`I2S*`, `TDM*`, `AUD_*`), debug/JTAG, connectivity control, camera clocks, and PMIC/PWRAP.
- Dependencies: Includes only `pinctrl-paris.h`; the actual consumer logic and register programming live outside this file. The macros encode all metadata into `struct mtk_pin_desc`.
- Integration role: Acts as the canonical mux capability table for MT6893. The pinctrl core will use this to expose pin names/functions and validate mux selections for device-tree consumers.
- Risks: The table is broad and multiplexes many mutually exclusive debug and functional paths on the same pads, so naming or mode-number mistakes would be hard to detect until runtime. Pins `220-226` are especially notable: they carry EINT metadata but only `MTK_FUNCTION(0, NULL)`, which looks like reserved or non-mux GPIO placeholders and could confuse generic tooling. Visible EINT numbering also becomes irregular there (`216, 217, 218, 219, 220, 222, 223`).
- Study notes: Unlike MT6878, no separate `mtk_eint_pin` table is visible here. That means either EINT routing is encoded differently for this SoC or the visible excerpt is intentionally limited to the mux table only.

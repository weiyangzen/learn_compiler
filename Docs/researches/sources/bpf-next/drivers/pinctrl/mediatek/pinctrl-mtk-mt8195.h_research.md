# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8195.h

Source group: `group-003010-a1f28c6d539e`
Grouped report: `Docs/researches/groups/group-003010-a1f28c6d539e_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8195.h`
- Purpose: static MT8195 pin database for the MediaTek Paris pinctrl stack; each `MTK_PIN(...)` entry describes one physical pad’s GPIO identity, EINT mapping, drive-strength group, and alternate mux functions.
- Important symbols: `mtk_pins_mt8195[]`, `MTK_PIN`, `MTK_EINT_FUNCTION`, `MTK_FUNCTION`, `DRV_GRP4`, `DRV_FIXED`. Most pins use `DRV_GRP4`; pins `144` onward are mostly fixed/placeholder entries with `MTK_FUNCTION(0, NULL)`.
- Dependencies: relies on `pinctrl-paris.h` for descriptor/macros and on the common Paris driver to consume `struct mtk_pin_desc`.
- Integration role: this header is pure SoC data. A separate MT8195 driver can wire `mtk_pins_mt8195` into `struct mtk_pin_soc` match data consumed by `mtk_paris_pinctrl_probe()`.
- Risks: correctness is entirely table-driven, so any mux label, EINT number, or drive-group typo becomes a runtime pinmux bug. Nonlinear EINT numbering near pins `156` to `164` (`216` to `224`) is an easy maintenance trap. Placeholder/fixed pins with `NULL` function names need special handling elsewhere.
- Study notes: the file shows MT8195 uses the “one pin, many `funcN` choices” Paris model rather than explicit per-group mux tables. Debug-monitor and JTAG functions are mixed directly into the pin list, not separated into debug-only metadata.

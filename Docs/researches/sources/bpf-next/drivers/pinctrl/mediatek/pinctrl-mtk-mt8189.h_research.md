# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8189.h

Source group: `group-003009-3d37970a542c`
Grouped report: `Docs/researches/groups/group-003009-3d37970a542c_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8189.h`

- Purpose: defines both `mtk_pins_mt8189[]` and `eint_pins_mt8189[]`, making MT8189 the only file in this set with a separate explicit EINT routing table.
- Important symbols/configuration: pin descriptors cover `GPIO0` through `GPIO210`; `GPIO183-210` are `DRV_FIXED`/`NULL` placeholders, while `GPIO182` is a real pad with `NO_EINT_SUPPORT`. The extra `MTK_EINT_PIN(...)` array supplies per-pin EINT-bank/line metadata beyond the simpler `MTK_EINT_FUNCTION(...)` embedded in each pin.
- Dependencies: depends on `pinctrl-paris.h` for both pin and EINT macros. The visible function naming mixes VLP/VCORE domains, VADSP, GBE, SCP, SSPM, APU/IPU/MCUPM JTAG, UFS/PCIe/USB, and RF/BPI signals.
- Integration role: this header looks like a newer-generation SoC description where GPIO muxing and interrupt routing are no longer representable by one flat per-pin tuple alone; the second table likely feeds EINT controller setup.
- Risks: there are now two coupled sources of truth that must stay aligned by pin number. The `eint_pins_mt8189[]` table also has a varying final flag (`0` or `1`) for selected pins, so consumers cannot assume uniform interrupt capabilities. `NO_EINT_SUPPORT` on a live functional pin (`GPIO182`) is another edge case generic code must handle.
- Study notes: this is the best file here for understanding how MediaTek models domain-split pads and non-trivial interrupt routing. If you are tracing EINT behavior, use this header before the older SoCs because it exposes the routing structure directly.

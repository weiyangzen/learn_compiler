# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8365.h

Source group: `group-003010-a1f28c6d539e`
Grouped report: `Docs/researches/groups/group-003010-a1f28c6d539e_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8365.h`
- Purpose: legacy MT8365 pin database for the older MediaTek pinctrl framework, not the Paris v2 path.
- Important symbols: `mtk_pins_mt8365[]` of type `struct mtk_desc_pin`; `MTK_PIN(PINCTRL_PIN(...), NULL, "mt8365", ...)` embeds a core `pinctrl_pin_desc` plus SoC-specific mux data. The final pins `147` to `155` are bias-related pads with only GPIO mode exposed here.
- Dependencies: includes `<linux/pinctrl/pinctrl.h>` and `pinctrl-mtk-common.h`, so it belongs to the pre-Paris MediaTek common driver family.
- Integration role: pure descriptor/header input to an MT8365-specific driver elsewhere; the common code will register these pins and expose mux/pinconf support based on the embedded function lists.
- Risks: table-only maintenance risk again dominates. Because this older format bakes the SoC name string (`"mt8365"`) and `PINCTRL_PIN(...)` into each entry, mechanical edits are verbose and easy to get wrong. Function aliases such as swapped MOSI/MISO or reused UART/I2S lines deserve extra review.
- Study notes: compared with Paris tables, this format is denser in macro nesting and carries fewer explicit drive-group annotations. The visible mux list also shows strong overlap between display, audio, storage, JTAG, and connectivity functions on shared pads.

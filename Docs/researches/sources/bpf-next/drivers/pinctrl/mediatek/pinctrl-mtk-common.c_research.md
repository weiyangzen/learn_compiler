# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-common.c

Source group: `group-003006-50b91773e2a9`
Grouped report: `Docs/researches/groups/group-003006-50b91773e2a9_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-common.c`
Purpose: Older shared MediaTek pinctrl/GPIO/pinconf implementation. It handles DT pinmux parsing, pinctrl/pinmux ops, GPIO ops, pull and drive configuration, and EINT integration for SoCs that use `struct mtk_pinctrl_devdata` rather than per-field register calculators.

Important symbols/configuration: `mtk_get_regmap()` implements the dual-regmap selection based on `type1_start/type1_end`. `mtk_pmx_gpio_set_direction()`, `mtk_gpio_set()`, and `mtk_pmx_set_mode()` are the basic GPIO/pinmux register writers. `mtk_pconf_set_ies_smt()` and `mtk_pconf_spec_set_ies_smt_range()` handle both uniform and irregular input-enable / Schmitt layouts. `mtk_pctrl_spec_pull_set_samereg()` programs special `PUPD/R1/R0` pins. `mtk_pconf_set_pull_select()` is the main old-style bias helper, with MT8365-specific override support. `mtk_pctrl_dt_subnode_to_map()` parses DT `pinmux` properties into pinctrl maps. `mtk_pctrl_init()` builds the full controller instance, registers pinctrl and GPIO chips, then optionally initializes EINT.

Dependencies: Uses pinctrl core helpers, regmap/syscon, OF, GPIO core, and `mtk-eint`. Consumes `pinctrl-mtk-common.h` SoC descriptors and device-tree encodings from `dt-bindings/pinctrl/mt65xx.h`.

Integration role: This is the generic execution layer for older SoC drivers such as MT8365 and MT8516. Those files contribute static metadata and special callbacks; this file does the runtime work.

Risks: The code relies on many SoC-provided callback quirks, making control flow nonuniform. `mtk_pconf_parse_conf()` only supports a limited config subset. The dual-regmap routing uses `pin >= type1_start && pin < type1_end`, so equal start/end disables the alternate regmap. There are also some visible naming inconsistencies (`pctl->chip` used as both pointer and value-like handle in calls) that are easy to misread during maintenance.

Study notes: This file shows the pre-v2 design philosophy: more ad hoc callbacks, less explicit register-field metadata. Compare it with common-v2 to understand why newer drivers moved to declarative field tables.

# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6797.c

Source group: `group-003002-e202e13aaa07`
Grouped report: `Docs/researches/groups/group-003002-e202e13aaa07_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6797.c`
Purpose: minimal MT6797 pinctrl registration file that only describes GPIO mode, direction, input, and output state.

Important symbols/configuration: `mt6797_pin_mode_range`, `mt6797_pin_dir_range`, `mt6797_pin_di_range`, and `mt6797_pin_do_range` each cover pins `0..261`. `mt6797_pinctrl_register_base_names[]` declares 5 bases (`gpio`, `iocfgl`, `iocfgb`, `iocfgr`, `iocfgt`). `mt6797_data` contains only the basic register calc tables, pin array, group count, and base names.

Dependencies: `pinctrl-mtk-mt6797.h` for `mtk_pins_mt6797`; `pinctrl-paris.h` for `PIN_FIELD`, `MTK_RANGE`, and the generic probe function.

Integration role: OF match `mediatek,mt6797-pinctrl` routes to the common Paris probe, but this SoC descriptor exposes far fewer configuration capabilities than the other MediaTek files shown.

Risks: no IES/SMT/pull/drive tables are registered here, so either those controls are unavailable, handled elsewhere, or intentionally unsupported in this subset. Consumers expecting richer pinconf operations would need to verify common-code fallbacks.

Study notes: this is the cleanest example of the Paris SoC wrapper when only basic GPIO mux/state programming is needed.

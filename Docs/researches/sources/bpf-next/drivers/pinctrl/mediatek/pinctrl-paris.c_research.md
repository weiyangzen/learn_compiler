# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-paris.c

Source group: `group-003010-a1f28c6d539e`
Grouped report: `Docs/researches/groups/group-003010-a1f28c6d539e_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-paris.c`
- Purpose: common MediaTek “Paris” pinctrl driver implementing pinmux, pinconf, GPIO, DT parsing, debugfs display, and EINT integration for newer MTK SoCs.
- Important symbols/configuration: custom pinconf params `MTK_PIN_CONFIG_TDSEL/RDSEL/PU_ADV/PD_ADV/DRV_ADV`; standard mux function name table `func0`…`func15`; conversion helpers `mtk_drv_adv_to_uA()` / `mtk_drv_uA_to_adv()`; probe path `mtk_paris_pinctrl_probe()`.
- Dependencies: `pinctrl-paris.h`, MTK common v2 types/hooks (`struct mtk_pinctrl`, `struct mtk_pin_desc`, `mtk_hw_get_value`, `mtk_hw_set_value`, `mtk_build_eint`, `mtk_eint_*`), DT binding macros from `dt-bindings/pinctrl/mt65xx.h`, generic pinctrl/gpio core APIs.
- Integration role: SoC-specific code contributes only the pin tables and SoC ops; this file turns them into a working pinctrl+gpio provider, creates one logical pinctrl group per pin, parses `pinmux = <MTK_PIN_NO|FUNC>` DT cells, and bridges pin configuration requests down to SoC callbacks.
- Risks: `mtk_pctrl_build_state()` allocates `ngrps` groups but iterates `npins`, so it implicitly assumes `ngrps == npins`. `mtk_desc` is a mutable static global descriptor that gets rewritten during probe. Advanced drive-strength handling is subtle: group-set will disable advanced mode unless `drive-strength-microamp` or `mediatek,drive-strength-adv` is present. Virtual GPIOs are special-cased for IRQ-only use and can surprise generic GPIO callers.
- Study notes: pin configuration is capability-driven. Many operations early-return `-ENOTSUPP` unless the SoC provided the matching hook (`bias_set_combo`, `adv_drive_get`, `adv_pull_set`, etc.). Debug output from `mtk_pctrl_show_one_pin()` compacts mux, dir, output/input, driving, SMT, IES, and pull state into a single formatted line.

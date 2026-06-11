# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6397.c

Source group: `group-003001-ebe4b3ac3547`
Grouped report: `Docs/researches/groups/group-003001-ebe4b3ac3547_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6397.c`
- Purpose: minimal PMIC pinctrl driver for MT6397, delegating almost everything to the legacy common MediaTek pinctrl core using the parent MFD regmap.
- Important symbols: `MT6397_PIN_REG_BASE`, `mt6397_pinctrl_data`, `mt6397_pinctrl_probe`, and `builtin_platform_driver`.
- Dependencies/integration: depends on `struct mt6397_chip` from the parent MFD and `mtk_pctrl_init()` from the common MediaTek pinctrl code.
- Risks/study notes: explicitly marks IES/SMT unsupported, so only basic direction/pull/data/mux features should be expected; this is the simplest example in the set of a pure register-offset wrapper around the common core.

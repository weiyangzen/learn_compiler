# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-moore.c

Source group: `group-003001-ebe4b3ac3547`
Grouped report: `Docs/researches/groups/group-003001-ebe4b3ac3547_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-moore.c`
- Purpose: generic MediaTek “Moore” backend for newer SoCs using generic DT pinctrl bindings, with integrated pinmux, pinconf, GPIO, and optional EINT support.
- Important symbols: custom pinconf params (`MTK_PIN_CONFIG_TDSEL`, `RDSEL`, `PU_ADV`, `PD_ADV`), mux/config ops, GPIO helpers, group/function builders, and `mtk_moore_pinctrl_probe`.
- Dependencies/integration: depends on `pinctrl-mtk-common-v2` hardware accessors, `mtk-eint`, generic pinctrl registration helpers, and SoC-provided `struct mtk_pin_soc`.
- Risks/study notes: `mtk_desc` is a mutable file-global descriptor rewritten during probe, so multiple instances would share state; `PIN_CONFIG_INPUT_ENABLE` ignores the return value of the optional IES write; group config getters require every pin in a group to report identical settings or return `-ENOTSUPP`.

# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-moore.h

Source group: `group-003001-ebe4b3ac3547`
Grouped report: `Docs/researches/groups/group-003001-ebe4b3ac3547_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-moore.h`
- Purpose: helper macros and declarations for SoC drivers using the Moore backend.
- Important symbols: `MTK_RANGE`, `MTK_PIN`, `PINCTRL_PIN_GROUP`, `PINCTRL_PIN_FUNCTION`, and `mtk_moore_pinctrl_probe`.
- Dependencies/integration: pulls in MediaTek EINT/common-v2 definitions and generic pinctrl headers; included by SoC-specific Moore drivers.
- Risks/study notes: these macros hide a fair amount of structure layout, especially `PINCTRL_PIN_GROUP(...).data = id##_funcs`, which is later interpreted as per-pin mux mode data by the core.

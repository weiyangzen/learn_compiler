# Research: sources/bpf-next/drivers/pinctrl/mediatek/mtk-eint.h

Source group: `group-003001-ebe4b3ac3547`
Grouped report: `Docs/researches/groups/group-003001-ebe4b3ac3547_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/mtk-eint.h`
- Purpose: public API and data model for the MediaTek EINT library, including no-op stubs when `CONFIG_EINT_MTK` is disabled.
- Important symbols: `struct mtk_eint_regs`, `mtk_eint_hw`, `mtk_eint_pin`, `mtk_eint_xt`, `mtk_eint`, exported debounce table declarations, and init/suspend/resume/debounce/lookup APIs.
- Dependencies/integration: consumers supply SoC hardware parameters plus GPIO translation callbacks; Moore/common drivers use this header directly.
- Risks/study notes: `struct mtk_eint` contains an unused-looking `int *dual_edge` alongside per-pin `dual_edge` flags in `struct mtk_eint_pin`, which suggests leftover or transitional state.

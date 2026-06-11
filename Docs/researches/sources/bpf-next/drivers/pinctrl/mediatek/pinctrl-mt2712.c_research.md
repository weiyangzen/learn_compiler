# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt2712.c

Source group: `group-003001-ebe4b3ac3547`
Grouped report: `Docs/researches/groups/group-003001-ebe4b3ac3547_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt2712.c`
- Purpose: MT2712 legacy MediaTek pinctrl devdata file with SoC-specific pull, IES/SMT, drive-strength, and EINT layout tables.
- Important symbols: `mt2712_spec_pupd`, `mt2712_smt_set`, `mt2712_ies_set`, drive group tables, `mt2712_pinctrl_data`, and OF match/probe registration.
- Dependencies/integration: uses the same legacy common probe path as MT2701 and shares `debounce_time_mt2701` for EINT debounce timing.
- Risks/study notes: another table-heavy file where subtle index/register mistakes are the main failure mode; visible EINT config (`ap_num = 229`) is larger than the pin table range shown here, so interrupt numbering is not simply “one IRQ per visible pin”.

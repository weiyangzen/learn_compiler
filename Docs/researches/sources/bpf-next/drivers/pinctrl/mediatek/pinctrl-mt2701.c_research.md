# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt2701.c

Source group: `group-003001-ebe4b3ac3547`
Grouped report: `Docs/researches/groups/group-003001-ebe4b3ac3547_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt2701.c`
- Purpose: MT2701/MT7623 legacy MediaTek pinctrl devdata file, mostly register mapping tables plus a few SoC-specific helper hooks.
- Important symbols: drive-strength group tables, `mt2701_spec_pupd`, IES/SMT tables, `mt2701_spec_pinmux_set`, `mt2701_spec_dir_set`, `mt2701_pinctrl_data`, and the OF matches for both `mt2701` and `mt7623`.
- Dependencies/integration: plugs into the legacy common probe `mtk_pctrl_common_probe`; reuses `debounce_time_mt2701` for EINT configuration.
- Risks/study notes: correctness is table-dominated and hard to validate locally; `mt2701_spec_pinmux_set()` only inspects `mode >> 3` to drive its special register bit, so it assumes a specific mux encoding beyond ordinary mode-field writes.

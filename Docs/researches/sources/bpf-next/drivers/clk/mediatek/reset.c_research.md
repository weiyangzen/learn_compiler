# Research: sources/bpf-next/drivers/clk/mediatek/reset.c

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/mediatek/reset.c`
- Purpose: generic MediaTek reset-controller implementation supporting both simple bit-set/clear-in-place registers and separate set/clear register layouts.
- Important symbols: `mtk_reset_update()`/`mtk_reset_update_set_clr()`, ops tables `mtk_reset_ops` and `mtk_reset_ops_set_clr`, `reset_xlate()`, and exported `mtk_register_reset_controller_with_dev()`.
- Dependencies: `regmap`, Linux reset-controller framework, and descriptor types from `reset.h`.
- Integration role: MediaTek clock drivers can attach reset control to the same syscon/regmap-backed block during probe.
- Risks: translated reset IDs depend on `rst_idx_map`; bad tables produce wrong reset lines rather than obvious failures. The set/clear variant assumes deassert register is exactly `+0x4` from assert register.
- Study notes: small file, but important because `clk-mtk.c` can optionally register reset control as part of the same provider lifecycle.

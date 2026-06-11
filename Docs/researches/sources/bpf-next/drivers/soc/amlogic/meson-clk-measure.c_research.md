# Research: sources/bpf-next/drivers/soc/amlogic/meson-clk-measure.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/amlogic/meson-clk-measure.c`
- Purpose: debugfs clock measurement driver for many Amlogic SoCs.
- Important symbols: large `clk_msr_*[]` clock ID/name tables per SoC; `meson_measure_id()` programs measurement registers and derives Hz; `meson_measure_best_id()` backs off measurement duration on overflow; debugfs files expose per-clock and summary output.
- Dependencies/config: platform MMIO converted to `regmap`, debugfs, `regmap_read_poll_timeout`, match data selecting clock table and register layout variant.
- Integration role: diagnostic/observability driver, not a clock provider.
- Risks: summary read aborts on the first failing clock; global `measure_lock` serializes all instances system-wide; no explicit debugfs cleanup is needed because the tree is process-global but probe failures after partial creation would leave nodes.
- Study notes: two register layouts exist (`msr_reg_offset` vs `_v2`), so SoC compatibility is mostly data-driven.

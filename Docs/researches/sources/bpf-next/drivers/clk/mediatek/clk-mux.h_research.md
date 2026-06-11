# Research: sources/bpf-next/drivers/clk/mediatek/clk-mux.h

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mux.h`
- Purpose: descriptor/macros for MediaTek mux/gate clocks and notifier data.
- Important symbols: `struct mtk_mux` captures register offsets, mux/gate/update/fence bits, optional parent remap table, and chosen `clk_ops`; `struct mtk_mux_nb` stores notifier state (`bypass_index`, `original_index`).
- Dependencies: Linux notifier/clock types and the ops exported by `clk-mux.c`.
- Integration role: SoC drivers instantiate mux tables with macros like `MUX_GATE_CLR_SET_UPD`, `MUX_GATE_FENC_CLR_SET_UPD`, and `MUX_GATE_HWV_FENC_CLR_SET_UPD`; common registration code consumes them.
- Risks: macros derive `num_parents` from array size, so mismatched `parent_index` arrays or unusual hardware encodings can corrupt parent selection semantics. Several macros hardwire ops variants, so choosing the wrong macro changes enable/status/register behavior.
- Study notes: the macro family maps directly to the ops tables in `clk-mux.c`; this is the quickest way to decode a platform mux entry.

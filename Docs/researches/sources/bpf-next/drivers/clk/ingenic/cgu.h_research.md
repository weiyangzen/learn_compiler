# Research: sources/bpf-next/drivers/clk/ingenic/cgu.h

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/ingenic/cgu.h`
- Descriptor model for the Ingenic CGU framework; defines `ingenic_cgu_pll_info`, `mux/div/gate/fixdiv/custom` metadata, the `CGU_CLK_*` type bitmask in `ingenic_cgu_clk_info`, and runtime containers `ingenic_cgu` and `ingenic_clk`.
- This header is effectively the ABI between SoC clock tables and `cgu.c`; study notes are that the `union` only makes sense for matching `type` bits, parent references are by index into the same table, and small metadata mistakes directly translate into wrong register programming.

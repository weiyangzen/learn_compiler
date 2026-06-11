# Research: sources/bpf-next/drivers/clk/mmp/clk-gate.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mmp/clk-gate.c`
- Purpose: custom gate clock implementation for MMP blocks where enable/disable values are arbitrary masked register patterns, not simple single-bit gates.
- Important symbols: `struct mmp_clk_gate`, `mmp_clk_gate_ops`, constructor `mmp_clk_register_gate()`. `MMP_CLK_GATE_NEED_DELAY` causes a post-enable `udelay(2000000/rate)` for two-cycle settling.
- Dependencies/integration: used by higher-level MMP registration helpers in `clk.c`; integrates as a normal `clk_ops` provider.
- Risks/study notes: delay calculation divides by `clk_hw_get_rate(hw)` with no zero-rate guard; correctness depends on `mask`, `val_enable`, and `val_disable` matching SoC register semantics exactly.

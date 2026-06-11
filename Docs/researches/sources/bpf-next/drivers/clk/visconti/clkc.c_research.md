# Research: sources/bpf-next/drivers/clk/visconti/clkc.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/visconti/clkc.c`
Core Visconti gate-clock implementation. `struct visconti_clk_gate` uses regmap offsets for clock on/off and associated reset on/off metadata; `visconti_clk_register_gates()` first creates per-gate fixed-factor divider clocks (`<name>_div`) then wraps them with gate clocks registered via `visconti_clk_register_gate()`. `visconti_init_clk()` allocates a flexible onecell provider and pre-fills all entries with `ERR_PTR(-ENOENT)`. Risks/study notes: reset-related fields are stored in the gate object but unused by current clk ops, `rs_idx = -1` is assigned to `u8` when `NO_RESET`, and disable status is checked with an extra reg read under the same spinlock path.

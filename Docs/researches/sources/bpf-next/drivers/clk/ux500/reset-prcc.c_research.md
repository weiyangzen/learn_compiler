# Research: sources/bpf-next/drivers/clk/ux500/reset-prcc.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/ux500/reset-prcc.c`
Implements a PRCC reset controller where reset lines are active low and arranged in sparse PRCC blocks. `PRCC_RESET_LINE(prcc_num, bit)` flattens a `(cluster, bit)` tuple into a reset ID; `u8500_prcc_reset_*` assert/deassert/reset lines by writing SET/CLEAR registers, and `u8500_prcc_reset_xlate()` validates two-cell DT specifiers. `u8500_prcc_reset_init()` remaps each CLKRST block and registers `reset_controller_dev`. Risks/study notes: `u8500_prcc_reset_base()` can return `NULL`, but callers do not guard against it; init logs remap failures but still registers the controller; `status()` inverts the status bit because reset is active low.

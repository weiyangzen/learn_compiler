# Research: sources/bpf-next/drivers/clk/ux500/reset-prcc.h

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/ux500/reset-prcc.h`
Declares the U8500 PRCC reset controller state: `struct u8500_prcc_reset` holds a `reset_controller_dev`, physical bases per sparse cluster, and remapped bases. It depends on `CLKRST_MAX` from `prcc.h` and exports `u8500_prcc_reset_init()`. Study note: this is a minimal state carrier; all policy lives in `reset-prcc.c`.

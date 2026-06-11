# Research: sources/bpf-next/drivers/clk/x86/clk-cgu.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/x86/clk-cgu.c`
Core CGU branch-clock implementation for Lightning Mountain. It supports fixed-rate, mux, divider, fixed-factor, gate, and custom dual-divider (`ddiv`) clocks using local runtime structs and descriptor macros from `clk-cgu.h`. Registration functions optionally initialize hardware fields (`CLOCK_FLAG_VAL_INIT`), and `lgm_clk_register_branches()` dispatches by `enum lgm_clk_type`. Risks/study notes: `MUX_CLK_SW` stores a software-only parent selector in the struct instead of hardware, gates can intentionally publish `NULL` for firmware-owned clocks, and `lgm_clk_ddiv_*` has special 2.5 predivide handling that depends on a live hardware bit.

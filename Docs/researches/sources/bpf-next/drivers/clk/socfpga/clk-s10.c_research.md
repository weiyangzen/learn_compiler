# Research: sources/bpf-next/drivers/clk/socfpga/clk-s10.c

Source group: `group-001181-e0c91de4402d`
Grouped report: `Docs/researches/groups/group-001181-e0c91de4402d_research.md`

## `sources/bpf-next/drivers/clk/socfpga/clk-s10.c`
Purpose: Stratix 10 clock-manager driver that instantiates the SoC clock tree from static descriptor tables, maps MMIO registers, and publishes a `clk_hw_onecell_data` provider.

Important symbols/configuration: large `clk_parent_data` mux tables define legal parents; `s10_pll_clks`, `s10_main_perip_c_clks`, `s10_main_perip_cnt_clks`, and `s10_gate_clks` describe PLLs, peripheral clocks, counters, and gates with register offsets/bit positions; `s10_clkmgr_init()` allocates `struct stratix10_clock_data`, initializes all slots to `-ENOENT`, registers clock classes, and calls `of_clk_add_hw_provider()`.

Dependencies/integration: depends on `dt-bindings/clock/stratix10-clock.h` for IDs and on helper constructors from `stratix10-clk.h`/its implementation (`s10_register_pll`, `s10_register_periph`, `s10_register_cnt_periph`, `s10_register_gate`). Integrates as a `platform_driver` matched by `"intel,stratix10-clkmgr"` and started via `core_initcall()`.

Risks: registration helpers log and continue on per-clock failure, so provider registration can succeed with a partially missing tree; correctness is table-driven, so bad offsets/parent tables silently miswire rates; no error check on `of_clk_add_hw_provider()` return.

Study notes: this file is mostly data modeling of hardware topology. Read it together with the helper implementations to understand how `gate_reg`, `div_reg`, `bypass_reg`, and fixed-divider fields are interpreted.

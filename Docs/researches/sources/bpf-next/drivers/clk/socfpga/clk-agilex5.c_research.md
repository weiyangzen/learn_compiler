# Research: sources/bpf-next/drivers/clk/socfpga/clk-agilex5.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/socfpga/clk-agilex5.c`
Builds the newer Agilex5 clock tree with string parent arrays instead of `clk_parent_data`, plus dedicated Agilex5 descriptor types. Important symbols are `agilex5_pll_clks`, `agilex5_main_perip_c_clks`, `agilex5_main_perip_cnt_clks`, `agilex5_gate_clks`, and the registration/init helpers culminating in `agilex5_clkmgr_init()`. It depends on `stratix10-clk.h` and local `clk.h` helper types such as `struct agilex5_gate_clock`; integration role is similar to `clk-agilex.c` but for a newer register/topology model. Study notes: many gate clocks carry mux, divider, and bypass metadata simultaneously, and several clocks are marked critical or ungated for subsystem reasons noted in comments.

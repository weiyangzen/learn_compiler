# Research: sources/bpf-next/drivers/clk/qcom/negcc-nord.c

Source group: `group-001160-b26fc0b2eef5`
Grouped report: `Docs/researches/groups/group-001160-b26fc0b2eef5_research.md`

## `sources/bpf-next/drivers/clk/qcom/negcc-nord.c`
- Purpose: Qualcomm NE GCC driver for the “nord” platform, focused on UFS PHY, USB2/USB3, QUPv3 wrapper 2 serial engines, SDCC4, GP clocks, and some GPU-related gates.
- Important symbols/configuration: `ne_gcc_gpll0`, `ne_gcc_gpll0_out_even`, and `ne_gcc_gpll2` are the root PLLs; `ne_gcc_parent_map_*` arrays describe mux encodings for TCXO, sleep clock, PLL outputs, PHY symbols, and USB pipe clocks. Shared RCGs such as `ne_gcc_qupv3_wrap2_s[0-6]_clk_src`, `ne_gcc_usb31_*_master_clk_src`, and `ne_gcc_ufs_phy_*_clk_src` carry most rate logic.
- Integration role: `ne_gcc_nord_clocks[]` exports all branch/source clocks to DT IDs from `qcom,nord-negcc.h`; `ne_gcc_nord_gdscs[]` exposes power domains for UFS and USB blocks; `ne_gcc_nord_resets[]` provides block resets. `ne_gcc_nord_driver_data` additionally registers DFS-capable QUP RCGs and a register post-config hook.
- Dependencies: uses standard Qualcomm clock framework primitives plus `clk-regmap-mux.h` and `clk-regmap-phy-mux.h` for PHY-derived sources. Several parents are external DT clocks (`DT_UFS_PHY_*`, `DT_USB3_PHY_*_PIPE_CLK`), so this controller sits between SoC root clocks and peripheral PHY/host drivers.
- Risks: clock topology mixes software-controlled and hardware-controlled clocks (`hw_clk_ctrl = true`), plus read-only postdividers and PHY muxes; debugging rate or parent issues requires following both controller state and external PHY outputs. `clk_nord_regs_configure()` forcibly enables memory-core behavior for two UFS clocks via `qcom_branch_set_force_mem_core()`, which is a hardware-specific quirk that could be easy to miss in bring-up.
- Study notes: QUPv3 wrapper clocks are a good example of reusable initialization patterns: shared frequency tables, per-engine `clk_init_data`, and DFS registration via `DEFINE_RCG_DFS`. USB pipe clocks are modeled as regmap muxes selecting either live PHY pipe input or TCXO fallback, which is important for reset/bring-up sequencing.

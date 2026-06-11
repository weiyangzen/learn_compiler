# Research: sources/bpf-next/drivers/clk/qcom/gcc-sar2130p.c

Source group: `group-001144-2486ebb74ee1`
Grouped report: `Docs/researches/groups/group-001144-2486ebb74ee1_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sar2130p.c`

- Purpose: GCC driver for the SAR2130P SoC, registering the clock tree, resets, and power domains behind the `"qcom,sar2130p-gcc"` compatible.
- Important symbols/configuration: DT-parent order is again explicit and limited to TCXO, sleep, PCIe pipe clocks, and the USB3 PHY wrapper pipe clock. Root PLLs are `gcc_gpll0/1/4/5/7/9`, with postdiv outputs `gcc_gpll0_out_even` and `gcc_gpll9_out_even`. Key integration tables are `gcc_sar2130p_clocks[]`, `gcc_sar2130p_resets[]`, `gcc_sar2130p_gdscs[]`, `gcc_dfs_clocks[]`, and `gcc_sar2130p_desc`.
- Dependencies: same Qualcomm clock framework pieces as the SA8775P driver except this file does not include `common.h` explicitly in the visible snippet. It depends on dt-binding IDs from `qcom,sar2130p-gcc.h`, platform/regmap APIs, Qualcomm PLL/RCG/branch/mux/phy-mux helpers, reset mapping, and GDSC support.
- Integration role: SAR2130P’s visible scope is narrower than SA8775P: PCIe 0/1, USB3 primary, SDCC1, PDM, GP clocks, DDRSS SPAD, display/video/GPU-related fabric clocks, and two QUPv3 wrappers. Probe registers DFS for QUPv3 serial sources, forces a few display/video/GPU clocks on, clears `GDSC_SLEEP_ENA_VOTE` via `regmap_write(regmap, 0x62204, 0x0)`, and then calls `qcom_cc_really_probe()`.
- Risks: large duplicated clock blocks still make register/bit copy-paste mistakes the primary risk. One visible point to double-check is `gcc_parent_map_7`, whose symbolic parent name is `P_GCC_GPLL1_OUT_EVEN` while the corresponding parent data uses `&gcc_gpll1.clkr.hw` and no `gpll1` postdiv object is defined in this file; that may be intentional naming legacy, but it is the strongest local inconsistency. As elsewhere, halt-check type selection and hardcoded probe-time always-on writes are hardware-sensitive.
- Study notes: compared with SA8775P, this file shows a leaner GCC composition and a different init timing choice via `subsys_initcall()`. It is also a good example of Qualcomm GCC drivers using GDSCs both for functional blocks and MMU/TBU vote domains, not only for peripherals.

# Research: sources/bpf-next/drivers/clk/qcom/gcc-ipq9574.c

Source group: `group-001134-9eb34755eb0e`
Grouped report: `Docs/researches/groups/group-001134-9eb34755eb0e_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-ipq9574.c`

- **Purpose:** Qualcomm GCC driver for IPQ9574. Like the IPQ8074 driver, it defines SoC clock/reset topology, but it also integrates interconnect-clock registration for fabric bandwidth voting.
- **Important symbols/configuration:**  
  `DT_*` must match DT binding clock order and are used directly in many `clk_parent_data` entries. Core roots are `gpll0/2/4`, `gpll0_out_main_div2`, and `gpll0_out_aux`. The file defines RCGs/branches for APSS, BLSP, PCIe0-3, USB0, SDCC1, NSS/NSSNOC, QDSS, WCSS, LPASS, ADSS, QPIC, and UNIPHY. `pcie*_pipe_clk_src` uses `clk_regmap_phy_mux`; `icc_ipq9574_hws[]` maps interconnect master/slave pairs to GCC clock IDs. Registration data lives in `gcc_ipq9574_clks[]`, `gcc_ipq9574_resets[]`, `gcc_ipq9574_hws[]`, and the ICC table.
- **Dependencies:** Linux CCF plus `interconnect-clk.h` / `interconnect-provider.h`, Qualcomm clock helpers, PHY mux support, and DT bindings for clocks, resets, and interconnect IDs (`qcom,ipq9574-gcc.h`, `qcom,ipq9574.h`).
- **Integration role:** `gcc_ipq9574_probe()` is simple and delegates to `qcom_cc_probe()`. The platform driver also sets `.sync_state = icc_sync_state`, so the GCC driver participates in interconnect synchronization. This file is therefore both a clock/reset provider and an ICC-backed fabric clock provider.
- **Risks / sharp edges:**  
  Parent mapping is dense and repetitive, so selector/index mistakes are easy. The `gcc_xo_gpll0_gpll0_aux_*` parent-data tables visibly use `&gpll0.clkr.hw` twice even though `P_GPLL0_OUT_AUX` and `gpll0_out_aux` exist separately; that may be intentional, but it is a clear verification point. Critical infrastructure clocks are present (`gcc_apss_*`, `pcnoc_bfdcd_clk_src`, `system_noc_bfdcd_clk_src`, `gcc_xo_clk`, `gcc_xo_div4_clk`), so edits can destabilize core fabric/debug paths. Reset definitions mix full block resets and per-interface ARES bits for the same subsystem.
- **Study notes:** Start with `gcc_ipq9574_desc` and `icc_ipq9574_hws[]` to see the exported surface. Then group the file by subsystem: PLL/parent tables, BLSP/APSS, PCIe, USB, SDCC/QPIC, NSS/fabric, QDSS/debug, resets. Compared with IPQ8074, this file is more DT-index-driven and more tightly coupled to the interconnect framework.

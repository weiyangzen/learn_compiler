# Research: sources/bpf-next/drivers/clk/qcom/gcc-sa8775p.c

Source group: `group-001144-2486ebb74ee1`
Grouped report: `Docs/researches/groups/group-001144-2486ebb74ee1_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sa8775p.c`

- Purpose: Qualcomm GCC driver for the SA8775P SoC. It describes PLLs, parent muxing, rate generators, branch gates, reset lines, and GDSC power domains, then registers them through `qcom_cc_*` helpers for the `"qcom,sa8775p-gcc"` device tree node.
- Important symbols/configuration: the top DT-parent enum must match the dt-binding clock order; internal parent IDs feed many shared `parent_map`/`clk_parent_data` tables. Core clock roots are `gcc_gpll0/1/4/5/7/9` plus `gcc_gpll0_out_even`. Large `freq_tbl` blocks drive PCIe, UFS, USB, EMAC, GP, SDCC, TSCSS, and QUPv3 wrapper clocks. `gcc_sa8775p_clocks[]`, `gcc_sa8775p_resets[]`, `gcc_sa8775p_gdscs[]`, and `gcc_sa8775p_desc` are the integration tables that expose the ABI-facing clock/reset/power IDs from the binding header.
- Dependencies: Linux common clock framework, regmap/platform-driver infrastructure, Qualcomm clock helper types from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, plus Qualcomm-specific `common.h`, `gdsc.h`, and `reset.h`. External parents come from DT indices such as TCXO, sleep clock, PCIe/UFS/USB PHY pipe or symbol clocks, and reference clocks.
- Integration role: this file is the hardware description layer for GCC on SA8775P. The probe path maps the MMIO block, registers DFS-capable RCGs for QUPv3 serial engines, forces selected AHB/XO clocks on for camera/display/GPU/video, applies a special `qcom_branch_set_force_mem_core()` workaround for `gcc_ufs_phy_ice_core_clk`, then publishes the clock/reset/power domain provider.
- Risks: this is heavily table-driven and repetitive, so offset/bit mismatches or wrong parent-map reuse are the main maintenance hazard. The comment about DT order is critical: enum drift would break binding compatibility. Mixed halt semantics (`BRANCH_HALT`, `_VOTED`, `_SKIP`, `_DELAY`) indicate hardware-specific sequencing requirements that are easy to regress. The probe’s always-on writes and force-mem-core tweak are board-critical policy embedded in the driver.
- Study notes: the file follows a standard recent Qualcomm GCC pattern: define roots, define parent maps, define RCG/mux/div sources, wrap them in branch clocks, declare reset/GDSC metadata, then publish everything via a single `qcom_cc_desc`. QUPv3 clocks are notable because they also opt into DFS with `DEFINE_RCG_DFS(...)`.

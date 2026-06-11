# Research: sources/bpf-next/drivers/clk/qcom/mmcc-apq8084.c

Source group: `group-001158-99e6efd8b08c`
Grouped report: `Docs/researches/groups/group-001158-99e6efd8b08c_research.md`

## `sources/bpf-next/drivers/clk/qcom/mmcc-apq8084.c`
Purpose: Qualcomm MMCC driver for APQ8084 multimedia clocks, resets, and power domains. It models PLLs, root clock generators (`clk_rcg2`), branch gates, reset lines, and GDSCs, then registers them through a `qcom_cc_desc` in `mmcc_apq8084_probe()`.

Important symbols/configuration: `mmpll0..mmpll4` and vote clocks define primary multimedia PLL sources; many parent maps (`mmcc_xo_*`) encode hardware mux indices separately from logical parent lists. Large `freq_tbl` arrays define allowed rates for AXI/AHB, camera, display, video, GPU, and VPU paths. `mmcc_apq8084_clocks[]`, `mmcc_apq8084_resets[]`, and `mmcc_apq8084_gdscs[]` are the ABI-facing registration tables keyed by DT binding IDs. Probe calls `qcom_cc_probe()`, then explicitly programs `mmpll1` and `mmpll3` via `clk_pll_configure_sr_hpm_lp()`.

Dependencies/integration role: depends on common Qualcomm clock framework pieces from `common.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `reset.h`, and `gdsc.h`, plus DT binding enums from `qcom,mmcc-apq8084.h`. This file is the SoC-specific wiring layer between Linux CCF and MMSS hardware blocks such as MDSS, CAMSS, Venus, Oxili GPU, OCMEM, and VPU.

Risks: the file is table-heavy, so correctness depends on register offsets, parent ordering, and binding indices matching hardware exactly. Two visible audit points stand out: `csi1phytimer_clk_src` uses `mmcc_xo_mmpll0_1_4_gpll0_map` but its `parent_data` comes from `mmcc_xo_mmpll0_mmpll1_gpll0`, which is an apparent map/data mismatch; `mmpll4.mode_reg = 0x0080` does not follow the surrounding `0x00a*` block and is worth cross-checking for copy/paste error. Runtime behavior also relies on `CLK_SET_RATE_PARENT` propagation across many downstream branches.

Study notes: read this as a layered graph: PLLs/votes -> parent maps -> `clk_rcg2` sources -> `clk_branch` consumers -> registration arrays. The GDSC definitions show which multimedia islands are power-gated and which clocks are listed as context-retention/control clocks (`cxcs`). For bring-up/debug, the registration arrays near the end are the quickest way to see the exported clock/reset/power-domain surface.

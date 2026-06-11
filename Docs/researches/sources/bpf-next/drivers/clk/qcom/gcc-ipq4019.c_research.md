# Research: sources/bpf-next/drivers/clk/qcom/gcc-ipq4019.c

Source group: `group-001131-2362e774c3dd`
Grouped report: `Docs/researches/groups/group-001131-2362e774c3dd_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-ipq4019.c`
- **Purpose:** Qualcomm GCC driver for IPQ4019. It models FEPLL-derived clocks, RCG sources, branch gates, and reset lines, then registers them through the common Qualcomm clock-controller framework.
- **Important symbols/configuration:** `struct clk_fepll_vco` and `struct clk_fepll` are the local extension points for FEPLL-backed clocks. `clk_fepll_vco_calc_rate()`, `clk_cpu_div_determine_rate()`, `clk_cpu_div_set_rate()`, and `clk_cpu_div_recalc_rate()` implement custom APSS CPU divider behavior, including nonlinear divider decoding and explicit `udelay(1)` after writes. Large `freq_tbl` arrays encode supported rates for APSS, BLSP, SDCC, USB, WCSS, etc. `gcc_ipq4019_clocks[]` and `gcc_ipq4019_resets[]` are the exported ABI-facing inventories keyed by DT binding IDs. `gcc_ipq4019_regmap_config` caps the register space at `0x2ffff`.
- **Dependencies:** Uses Qualcomm clock framework pieces from `clk-rcg.h`, `clk-branch.h`, `clk-regmap-divider.h`, `reset.h`, plus Linux `regmap`, `clk-provider`, and DT bindings from `qcom,gcc-ipq4019.h`. Runtime behavior depends on `qcom_find_freq()`, `qcom_cc_probe()`, and the shared `clk_rcg2_ops` / `clk_branch2_ops`.
- **Integration role:** This file is the SoC-specific topology description. Device tree matches `"qcom,gcc-ipq4019"`, probe registers all clocks/resets, and a CPU clock notifier forces `apps_clk_src` onto safe parent index `2` (`fepll500`) before APSS rate changes.
- **Risks:** The FEPLL/VCO math reads raw divider fields with no visible guard against `refclkdiv == 0`; the driver assumes hardware/programming is sane. Parent-map numbering is highly positional, so mismatches between `parent_map`, `parent_data`, binding IDs, and `gcc_ipq4019_cpu_safe_parent` would silently misroute clocks. Some branches share the same enable register/bit patterns for related outputs, which is easy to misread during maintenance.
- **Study notes:** The main thing to trace is the layering: FEPLL source -> `clk_rcg2` source selector -> `clk_branch` gate. The APSS path is the only clearly custom rate-control path; most others are declarative frequency tables plus standard RCG/branch ops.

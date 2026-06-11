# Research: sources/bpf-next/drivers/clk/qcom/gcc-msm8976.c

Source group: `group-001140-f2901381a05b`
Grouped report: `Docs/researches/groups/group-001140-f2901381a05b_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-msm8976.c`

- **Purpose:** Qualcomm GCC driver for MSM8956/MSM8976-class SoCs. The file is mostly a declarative clock tree: PLL roots, parent mux maps, `clk_rcg2` rate generators, `clk_branch` gates, reset lines, GDSC power domains, and the top-level `qcom_cc_desc` used at probe.
- **Important symbols/configuration:** Root PLLs are `gpll0`, `gpll2`, `gpll3`, `gpll4`, `gpll6`, with voteable wrappers like `gpll0_vote`. `gpll3` is explicitly configured via `gpll3_config` for a fixed 1100 MHz operating point. The parent-selection tables (`gcc_parent_map_*`, `gcc_parent_data_*`) are central because every downstream RCG references them.
- **Clock topology:** The file fans out into subsystem-specific sources and branches for APSS, BLSP serial blocks, camera (`camss_*`), display (`mdss_*`), GPU (`gfx3d` / oxili), storage (`sdcc*`), USB, crypto, and video (`venus`). Most consumer-visible clocks are branch gates whose parent is a single `clk_rcg2` source with `CLK_SET_RATE_PARENT`.
- **Critical clocks:** `gpll0_vote` and `apss_ahb_clk_src` are marked `CLK_IS_CRITICAL`; comments explain that APSS AHB is required for CPU-to-SoC communication. Probe also forces some always-needed hardware state with direct `regmap_update_bits()` calls.
- **Variant handling:** `gcc_msm8976_probe()` special-cases `"qcom,gcc-msm8976-v1.1"` by mutating `sdcc1_apps_clk_src` to use `gcc_parent_map_v1_1`, `ftbl_sdcc1_8976_v1_1_apps_clk_src`, and `sdcc1_apps_clk_src_8976v1_1_init`. This is the only visible per-compatible clock-tree divergence.
- **Power/reset integration:** `gcc_msm8976_gdscs` defines domains for Venus, MDSS, JPEG, VFE0/1, CPP, and Oxili GX/CX. `gcc_msm8976_resets` exposes a small reset map for USB, CAMSS, and MSS. These are bundled into `gcc_msm8976_desc` with the regmap definition.
- **Dependencies:** Uses the Qualcomm common clock framework helpers from `common.h`, `clk-pll.h`, `clk-branch.h`, `clk-rcg.h`, `gdsc.h`, and `reset.h`, plus DT clock IDs from `dt-bindings/clock/qcom,gcc-msm8976.h`. Runtime parent names like `"xo"`, `"xo_a"`, `"dsi0pll"`, `"dsi1pll"` must be provided by the DT/other clock providers.
- **Probe behavior:** After mapping the register space with `qcom_cc_map()`, probe adjusts Oxili/GMEM clock timing fields, configures `gpll3` with `clk_pll_configure_sr_hpm_lp()`, enables APSS AUX2 at register `0x60000`, then registers everything with `qcom_cc_really_probe()`.
- **Risks / review points:** The driver mutates static global clock objects in probe for the v1.1 variant, which is simple but couples compatibility handling to global state. The file is register-offset heavy, so copy/paste mistakes are hard to spot. Several frequency tables use fractional divisors like `2.5`, `3.5`, `4.5`, so correctness depends on the `F()` macro and downstream divider encoding.
- **Study notes:** Read this file in layers: PLL roots -> parent maps -> `freq_tbl` definitions -> `clk_rcg2` sources -> `clk_branch` consumers -> `gcc_msm8976_clocks[]` export table -> reset/GDSC arrays -> probe. The export table is the quickest way to see what DT-visible clock IDs actually exist.

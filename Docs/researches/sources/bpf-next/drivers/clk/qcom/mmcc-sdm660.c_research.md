# Research: sources/bpf-next/drivers/clk/qcom/mmcc-sdm660.c

Source group: `group-001160-b26fc0b2eef5`
Grouped report: `Docs/researches/groups/group-001160-b26fc0b2eef5_research.md`

## `sources/bpf-next/drivers/clk/qcom/mmcc-sdm660.c`
- Purpose: Qualcomm MMCC driver for SDM660/SDM630 multimedia clocks, resets, and GDSCs. It models PLLs, clock source generators (`clk_rcg2`), branch gates, power domains, reset lines, and registers them through `qcom_cc_really_probe()`.
- Important symbols/configuration: `mmpll0/3/4/5/6/7/8/10` define multimedia PLLs; `mmpll3_config`..`mmpll10_config` program alpha PLL parameters in probe. Large `parent_map`/`clk_parent_data` arrays encode mux select values for XO, GPLL0, MMPLLs, DSI, DP PHY, and sleep clock inputs. Frequency tables such as `ftbl_cpp_clk_src`, `ftbl_vfe0_clk_src`, `ftbl_video_core_clk_src` define supported rates and source/divider combinations.
- Integration role: `mmcc_660_clocks[]` exports the DT-binding clock IDs from `qcom,mmcc-sdm660.h`; `mmcc_sdm660_gdscs[]` exposes multimedia power domains like `venus_gdsc`, `mdss_gdsc`, `camss_top_gdsc`; `mmcc_660_resets[]` exposes `MDSS_BCR` and `CAMSS_MICRO_BCR`. `mmcc_660_match_table` supports both `"qcom,mmcc-sdm660"` and `"qcom,mmcc-sdm630"`.
- Dependencies: built on Qualcomm common clock framework helpers from `common.h`, `clk-alpha-pll.h`, `clk-rcg.h`, `clk-branch.h`, `clk-regmap-divider.h`, `gdsc.h`, and `reset.h`. External parents come from DT fw names like `"xo"`, `"gpll0"`, DSI PLLs, and DP PHY clocks.
- Risks: this file is table-heavy and register-offset sensitive; incorrect parent-map values or frequency entries would silently route wrong hardware clocks. `sdm630_clock_override()` mutates the global descriptor at runtime by nulling second-DSI clocks, so multi-instance assumptions would be fragile. Comments call out hardware quirks: MDSS byte interface dividers do not support div-3 via the current op, and `bimc_smmu_gdsc` is intentionally disabled because it can hang the multimedia subsystem.
- Study notes: the structure is repetitive and follows a clear pattern: source clock (`clk_rcg2`) -> branch gate (`clk_branch`) -> descriptor array entry. Probe only configures a subset of PLLs explicitly, while voteable PLLs `mmpll0` and `mmpll6` rely on enable votes instead of per-probe programming.

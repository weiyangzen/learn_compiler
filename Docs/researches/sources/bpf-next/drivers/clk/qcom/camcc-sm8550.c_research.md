# Research: sources/bpf-next/drivers/clk/qcom/camcc-sm8550.c

Source group: `group-001122-79aa4b8a680b`
Grouped report: `Docs/researches/groups/group-001122-79aa4b8a680b_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sm8550.c`

- Purpose: SM8550 CAMCC driver for an even larger camera subsystem, adding CRE, DRV, `cci_2`, `jpeg_1`, extra CSI/CSIPHY lanes (`6` and `7`), and separate DSP clock sources for each IFE.
- Important symbols/configuration: thirteen PLLs (`cam_cc_pll0`..`pll12`), many parent maps reflecting normal vs AO TCXO and multiple PLL families, a large `cam_cc_sm8550_clocks[]` export table, nine GDSCs with explicit wait timings and `RETAIN_FF_ENABLE`, and `cam_cc_sm8550_driver_data` with PLL registration plus critical CBCR संरक्षण for GDSC and sleep clock registers.
- Dependencies: Linux CCF and Qualcomm CAMCC support from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`; dt IDs come from `dt-bindings/clock/qcom,sm8550-camcc.h`.
- Integration role: `qcom_cc_probe()` registers the descriptor with RPM support enabled. This file is purely declarative at probe time: no compatible-specific rewrites, just a single `qcom,sm8550-camcc` path.
- Visible design patterns: high-throughput functional clocks use dedicated PLL domains (`pll3/4/5` for IFE cores, `pll10/11/12` for IFE DSPs, `pll6/7` for SFE, `pll8` for BPS, `pll1` for IPE NPS); most `clk_rcg2` instances use `clk_rcg2_shared_ops`; power domains now carry explicit enable/disable wait values.
- Risks: the file is extremely copy-paste heavy, so register-offset drift is a realistic failure mode; several parent/frequency tables use non-obvious fractional divisors; `P_CAM_CC_PLL9_OUT_ODD` is present in parent maps but is backed by `&cam_cc_pll9.clkr.hw` rather than a separate odd post-divider object, which is a naming/representation quirk worth double-checking when tracing rates.
- Study notes: compared with SM8450, the notable architectural change is finer-grained clock partitioning, especially separate DSP sources and more always-preserved infrastructure. If studying dependency chains, start from a branch clock like `cam_cc_ife_0_dsp_clk`, follow it to its dedicated source RCG, then to the specific PLL output and GDSC protecting that block.

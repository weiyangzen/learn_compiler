# Research: sources/bpf-next/drivers/clk/qcom/mmcc-msm8974.c

Source group: `group-001158-99e6efd8b08c`
Grouped report: `Docs/researches/groups/group-001158-99e6efd8b08c_research.md`

## `sources/bpf-next/drivers/clk/qcom/mmcc-msm8974.c`
Purpose: MMCC driver shared between MSM8974 and the cut-down MSM8226 variant. It registers multimedia clocks, resets, and GDSCs for display, camera, Venus, Oxili, and OCMEM-related blocks, with probe-time specialization for the matched compatible.

Important symbols/configuration: `mmpll0..mmpll3` plus vote clocks provide the main sources; `mmpll1_config` and `mmpll3_config` are only programmed on MSM8974 via `clk_pll_configure_sr_hpm_lp()`. `msm8226_clock_override()` is the key variant hook: it rewrites selected `freq_tbl` pointers for AXI, VFE, MDP, VCODEC, MCLK, and CPP clocks to MSM8226-specific limits instead of defining separate source instances. Two separate exported surfaces exist: `mmcc_msm8226_desc` and `mmcc_msm8974_desc`, each with its own clock table, resets, and GDSC list.

Dependencies/integration role: uses the Qualcomm clock/reset/GDSC helpers plus DT binding enums from `qcom,mmcc-msm8974.h`. This file is the SoC-specific connectivity layer between CCF and multimedia hardware for two related chips, especially around CAMSS, MDSS, Venus, and GPU/OCMEM blocks.

Risks: like the MSM8960 file, this driver mutates global objects at probe time for the variant path, here by replacing `freq_tbl` pointers in shared clock structs. That is simple but makes correctness depend on single-instance assumptions. The MSM8226 subset also reuses many shared structs while exposing a reduced registration table, so missing or mismatched overrides are an easy maintenance hazard. Table accuracy is again critical because clock parents, fractional divisors, and reset offsets are encoded entirely in static data.

Study notes: understand this file by separating the common definitions from the variant-specific surfaces. `msm8226_clock_override()` and the two `*_clocks[]` / `*_gdscs[]` arrays tell most of the story about how MSM8226 differs from MSM8974. The GDSC blocks are also useful because they show power-domain topology differences, including `oxili_cx_gdsc_msm8226` replacing the MSM8974-style parented `oxilicx_gdsc`.

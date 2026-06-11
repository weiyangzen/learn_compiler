# Research: sources/bpf-next/drivers/clk/qcom/mmcc-msm8994.c

Source group: `group-001159-bc6f0e332dd8`
Grouped report: `Docs/researches/groups/group-001159-bc6f0e332dd8_research.md`

## `sources/bpf-next/drivers/clk/qcom/mmcc-msm8994.c`
- Purpose: Qualcomm MMCC driver for MSM8994/MM8992 multimedia clock, reset, and power-domain control. It models PLLs, RCG sources, branch gates, GDSCs, one reset, and registers them through `qcom_cc_map()` / `qcom_cc_really_probe()`.
- Important symbols/configuration: parent enums/maps (`P_XO`, `P_GPLL0`, `P_MMPLL*`, DSI/HDMI sources), five alpha PLL families (`mmpll0/1/3/4/5` with early + postdiv variants), many `freq_tbl` tables for camera/display/video paths, `mmcc_msm8994_clocks[]`, `mmcc_msm8994_gdscs[]`, `mmcc_msm8994_resets[]`, and `mmcc_msm8994_desc`. `mmpll_p_config` only sets `.post_div_mask = 0xf00`.
- Dependencies: uses Qualcomm common clock framework pieces from local headers (`common.h`, `clk-alpha-pll.h`, `clk-rcg.h`, `clk-branch.h`, `gdsc.h`, `reset.h`) plus DT binding IDs from `qcom,mmcc-msm8994.h`. Many parents are firmware-provided external clocks such as `xo`, `gpll0`, DSI PLLs, and HDMI PLL.
- Integration role: exports indexed clocks/GDSCs expected by DT consumers for CAMSS, MDSS, Venus, GPU (`oxili_*`), FD, and MMSS interconnect blocks. Probe special-cases `qcom,mmcc-msm8992` by removing unsupported clocks/GDSCs and swapping several frequency tables before registration.
- Risks: probe mutates shared global arrays/pointers (`mmcc_msm8994_desc.clks`, `.gdscs`, multiple `*.freq_tbl` fields) for the 8992 variant, so a later probe of a true 8994 instance would inherit the 8992 modifications. Several comments indicate uncertainty in source coverage, e.g. `P_MMPLL5` “Is this one even used by anything?” and incomplete frequency coverage notes.
- Study notes: structure is “PLL/root source/branch/GDSC/descriptor/probe”. Useful anchors are `mmcc_msm8994_clocks[]` for ABI-visible IDs and the 8992 branch in `mmcc_msm8994_probe()` for SoC deltas.

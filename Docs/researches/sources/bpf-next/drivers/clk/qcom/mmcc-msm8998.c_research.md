# Research: sources/bpf-next/drivers/clk/qcom/mmcc-msm8998.c

Source group: `group-001159-bc6f0e332dd8`
Grouped report: `Docs/researches/groups/group-001159-bc6f0e332dd8_research.md`

## `sources/bpf-next/drivers/clk/qcom/mmcc-msm8998.c`
- Purpose: MMCC driver for MSM8998. It defines multimedia/display/camera/video clocks, resets, and GDSCs using FABIA PLLs and a broader display pipeline including DP clocks.
- Important symbols/configuration: PLL layer is `mmpll0/1/3/4/5/6/7/10` plus `*_out_even` postdiv outputs using `post_div_table_fabia_even`. Parent maps combine external `gpll0`/`gpll0_div` with those even outputs, and add DP-specific parents (`P_DPVCO`, `P_DPLINK`). Key root sources include `dp_*`, `rot_clk_src`, `video_*_clk_src`, `vfe*`, `cpp`, `csi*`, `csiphy`, `maxi`, `axi`, and `ahb`.
- Dependencies: same Qualcomm clock framework and DT binding header `qcom,mmcc-msm8998.h`. Several parents are external firmware clocks (`xo`, `gpll0`, `gcc_mmss_gpll0_div_clk`, DSI/HDMI/DP PLL outputs).
- Integration role: provides clock/reset/power-domain topology for MDSS (including HDMI/DP), CAMSS, video subcores, FD, MNOC/BIMC SMMU, and VMEM. Registration is straightforward: `qcom_cc_map()` then `qcom_cc_really_probe()` with no SoC-variant patching.
- Risks: several branches use `BRANCH_HALT_SKIP` or separate hardware clock-gating fields (`hwcg_reg` / `hwcg_bit`), so software-visible enable state may not fully reflect hardware gating. Parent names for DSI sources (`"dsi0dsi"`, `"dsi1dsi"`) differ from earlier-generation naming and must match firmware/DT expectations exactly.
- Study notes: this file is cleaner than 8994/8996 because there is no runtime mutation of descriptor contents. To understand it quickly, follow the hierarchy `FABIA PLL -> RCG freq table -> branch gate -> GDSC`, then use `mmcc_msm8998_clocks[]` as the exported-ID index.

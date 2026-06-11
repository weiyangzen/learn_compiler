# Research: sources/bpf-next/drivers/clk/qcom/camcc-x1e80100.c

Source group: `group-001123-1d234e7a77b3`
Grouped report: `Docs/researches/groups/group-001123-1d234e7a77b3_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-x1e80100.c`
- **Purpose:** Qualcomm CAMCC driver for `qcom,x1e80100-camcc`, providing camera clocks, resets, and power domains for the X1E80100 platform.
- **Important symbols/configuration:** Mixed PLL setup: `cam_cc_pll0/1/3/4/6/8` use `LUCID_OLE`, while `cam_cc_pll2` uses `RIVIAN_EVO`. RCGs cover BPS, CAMNOC AXI, CCI[0-1], CPHY RX, CSI phy timers [0-5], CSID, IFE[0-1], IFE-lite, ICP, IPE NPS, JPEG, MCLK[0-7], SFE_0, AHB, sleep, and XO. Notably, some sources use `clk_rcg2_ops` instead of `clk_rcg2_shared_ops`, especially CCI/MCLK/XO/sleep-related blocks.
- **Dependencies:** Same Qualcomm common-clock stack and Linux platform-driver plumbing, with DT ABI from `dt-bindings/clock/qcom,x1e80100-camcc.h`. The descriptor again sets `use_rpm = true`.
- **Integration role:** Exposes a smaller camera complex than SM8650: BPS, IFE[0-1], IFE-lite, ICP, IPE, SFE_0, plus external-facing MCLK and CSI/CSID infrastructure. `cam_cc_titan_top_gdsc` is the top power domain; other GDSCs point to it. The forward declaration of `cam_cc_titan_top_gdsc` exists only to allow earlier child-domain initializers to reference its `pd`.
- **Risks:** Parent-data naming is slightly inconsistent (`cam_cc_parent_data_6_ao` is for sleep; `cam_cc_parent_data_7_ao` is XO/AO), so edits require care. This file mixes shared and non-shared RCG ops, which suggests semantic differences in update behavior; swapping ops casually would be risky. As in the other files, the large static mapping tables are vulnerable to offset or binding-index mistakes.
- **Study notes:** This driver looks like an earlier/smaller generation relative to SM8650: fewer CSI timers, only one SFE, and fewer PLLs than SM8650. To study it efficiently, trace one full path such as `cam_cc_pll0` -> `cam_cc_parent_map_0` -> `cam_cc_ife_lite_clk_src` -> `cam_cc_ife_lite_clk` -> `cam_cc_x1e80100_clocks[]`, then compare that pattern across other functional blocks.

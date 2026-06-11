# Research: sources/bpf-next/drivers/clk/qcom/camcc-kaanapali.c

Source group: `group-001118-e450781be68e`
Grouped report: `Docs/researches/groups/group-001118-e450781be68e_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-kaanapali.c`
Purpose: full camera clock controller for Kaanapali, defining PLLs, postdivs, dozens of RCG/branch clocks, power domains (GDSCs), and reset lines for the camera subsystem.

Important symbols/configuration:
- PLL block:
  - Eight PLLs `cam_cc_pll0`..`cam_cc_pll7`
  - Several postdiv outputs (`*_out_even`, `*_out_odd`) feeding downstream clock trees
- Source clocks:
  - Many `clk_rcg2` instances for CAMNOC, CCI, CSI timers, CSID/CPHY, CRE, ICP, IFE Lite, IPE, JPEG, OFE, TFE, debug, AHB/XO
  - Frequency tables encode the supported operating points directly
- Branch clocks:
  - Large set of leaf/interface clocks, often with `CLK_SET_RATE_PARENT`
- Power/reset:
  - GDSCs: `cam_cc_titan_top_gdsc`, `cam_cc_ipe_0_gdsc`, `cam_cc_ofe_gdsc`, `cam_cc_tfe_[0-2]_gdsc`
  - reset map entries like `CAM_CC_DRV_BCR`, `CAM_CC_ICP_BCR`, `CAM_CC_TFE_*_BCR`
- Common-driver integration:
  - `cam_cc_kaanapali_desc` includes clocks, resets, GDSCs, `use_rpm = true`, alpha PLL metadata, and raw critical CBCRs

Dependencies/integration:
- Uses Qualcomm camera DT bindings `qcom,kaanapali-camcc.h`.
- Leans heavily on the common Qualcomm clock framework plus alpha PLL, branch, RCG, reset, and GDSC helpers.
- Parent references are a mix of DT parent indices and internal PLL/postdiv `clk_hw` pointers.

Risks:
- This file is heavily table-driven and very large; consistency between frequency tables, parent maps, branch names, reset IDs, and GDSC relationships is the main maintenance challenge.
- Frequency tables use fractional divisors such as `1.5`, `2.5`, `3.5`, `4.5`, `8.5`; correctness depends on the `F()` macro and RCG implementation supporting those encodings exactly.
- Several subsystem clocks share common sources; rate changes can have wide fan-out because almost every branch sets `CLK_SET_RATE_PARENT`.
- Raw critical CBCR register addresses are maintained separately from clock object definitions, so register drift is possible.

Study notes:
- The structure is: PLLs/postdivs -> RCG source clocks -> branch clocks -> optional GDSC/reset control around functional blocks.
- Groupings in the names reflect camera IP blocks directly: CAMNOC, CCI, CSID/CSIPHY, CRE, ICP, IFE Lite, IPE, OFE, TFE, QDSS.

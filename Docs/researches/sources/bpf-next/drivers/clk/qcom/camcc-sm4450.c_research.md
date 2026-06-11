# Research: sources/bpf-next/drivers/clk/qcom/camcc-sm4450.c

Source group: `group-001121-7578746c3b04`
Grouped report: `Docs/researches/groups/group-001121-7578746c3b04_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sm4450.c`
- Purpose: SM4450 camera clock controller for a newer Qualcomm CAMCC block, with clocks, one top-level GDSC, and explicit reset lines.
- Important symbols/configuration: five PLLs with mixed implementations (`lucid_evo` for PLL0/1/3/4, `rivian_evo` for PLL2); multiple parent maps (`cam_cc_parent_map_0..7`) modeling different mux layouts; broad RCG coverage for BPS, CAMNOC, CCI, CRE, CSI timers, ICP, MCLK, OPE, and TFE; `cam_cc_sm4450_resets[]` exposes per-block BCR registers; `cam_cc_camss_top_gdsc` is the only GDSC in this file.
- Dependencies/integration: uses Qualcomm clock/reset/GDSC helpers plus `qcom,sm4450-camcc.h`; the driver registers on `compatible = "qcom,sm4450-camcc"` and feeds `qcom_cc_really_probe()` with clocks, resets, and GDSCs.
- Risks/quirks visible here: several freq tables depend on `CLK_SET_RATE_PARENT`, so requested rates can imply PLL retuning rather than simple divider changes; large reuse of tables (`ftbl_cam_cc_bps_clk_src`, `ftbl_cam_cc_cphy_rx_clk_src`, `ftbl_cam_cc_mclk0_clk_src`) means edits affect multiple domains; only one GDSC is modeled, so power partitioning is much flatter than older CAMCC files.
- Study notes: this file is a good reference for the more modern CAMCC pattern where resets are first-class in `qcom_cc_desc`, and where PLL configuration is declared as immutable `const` data instead of being assembled in probe.

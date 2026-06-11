# Research: sources/bpf-next/drivers/clk/qcom/gcc-msm8939.c

Source group: `group-001138-b13681bf2f4f`
Grouped report: `Docs/researches/groups/group-001138-b13681bf2f4f_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-msm8939.c`
- Purpose: Qualcomm GCC driver for MSM8939. It is almost entirely hardware description data for the Common Clock Framework: PLLs, root clock generators (`clk_rcg2`), branch gates, GDSCs, resets, regmap layout, and platform-driver registration for `qcom,gcc-msm8939`.
- Important symbols/configuration: `gpll0..gpll6`, `bimc_pll`, vote clocks, many `parent_map`/`clk_parent_data` tables, frequency tables (`ftbl_*`), large `gcc_msm8939_clocks[]` index map keyed by dt-bindings IDs, `gcc_msm8939_resets[]`, `gcc_msm8939_gdscs[]`, `gcc_msm8939_desc`, and `gcc_msm8939_probe()`. Probe explicitly configures `gpll3` and `gpll4` via `clk_pll_configure_sr_hpm_lp()`.
- Dependencies: Linux CCF pieces (`clk-pll`, `clk-rcg`, `clk-branch`, `clk-regmap`), Qualcomm clock common helpers (`common.h`, `reset.h`, `gdsc.h`), `regmap`, reset controller APIs, and DT binding IDs from `qcom,gcc-msm8939.h`.
- Integration role: exposes clock/reset/power-domain IDs used by DT consumers for BLSP, CAMSS, MDSS, Venus, Oxili GPU, PDM, SDCC, USB, crypto, audio/ultaudio, and SMMU/TBU blocks. The array indices are effectively ABI: consumers expect the dt-binding constants to land on the right `clk_regmap`.
- Visible design pattern: older non-alpha PLL style plus vote bits in shared enable registers; most functional clocks are two-stage definitions: source `clk_rcg2` plus `clk_branch` gate. Camera/display/media sections are especially dense, with GDSCs for Venus/MDSS/JPEG/VFE/Oxili and matching AXI/AHB/per-core clocks.
- Risks: this file is data-heavy and easy to break with copy/paste mistakes. A few definitions visibly merit cross-checking:
  - `gcc_xo_gpll1_epi2s_emclk_sleep_parent_data[]` names GPLL1 in the map but points at `gpll0_vote.hw`.
  - `ultaudio_lpaif_aux_i2s_clk_src` uses `gcc_xo_gpll1_emclk_sleep_map` but `gcc_xo_gpll1_esi2s_emclk_sleep_parent_data`.
  - `usb_fs_system_clk_src` and `usb_fs_ic_clk_src` use `gcc_xo_gpll0_map` while their parent-data arrays reference GPLL6 as well.
- Study notes: read this as a register catalog, not algorithmic code. The useful path is `parent map -> freq table -> rcg -> branch -> exported ID -> reset/GDSC companion`. The ultaudio block and the explicit PLL programming in probe are the main areas that are more than simple table wiring.

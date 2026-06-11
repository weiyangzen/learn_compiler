# Research: sources/bpf-next/drivers/clk/qcom/mmcc-msm8996.c

Source group: `group-001159-bc6f0e332dd8`
Grouped report: `Docs/researches/groups/group-001159-bc6f0e332dd8_research.md`

## `sources/bpf-next/drivers/clk/qcom/mmcc-msm8996.c`
- Purpose: MMCC driver for MSM8996, covering multimedia fabric clocks, GPU/video/display/camera clocks, resets, and power domains. Compared with 8994 it adds richer interconnect blocks (`mmagic_*`, SMMU, GPU, VMEM) and a registered fixed-factor helper clock.
- Important symbols/configuration: `gpll0_div` is a local `clk_fixed_factor` exposed via `mmcc_msm8996_hws[]`; PLL set includes `mmpll0/1/2/3/4/5/8/9` with different VCO tables (`mmpll_p_vco`, `mmpll_gfx_vco`, `mmpll_t_vco`). Large parent-map families combine MMPLL outputs with `gpll0` / `gpll0_div`. Descriptor arrays are `mmcc_msm8996_clocks[]`, `mmcc_msm8996_gdscs[]`, and `mmcc_msm8996_resets[]`.
- Dependencies: same Qualcomm clock framework headers plus DT binding IDs from `qcom,mmcc-msm8996.h`. Many branch clocks depend on external GCC-provided names such as `gcc_mmss_noc_cfg_ahb_clk`; display paths depend on DSI/HDMI parents; GPU/video paths depend on local MMPLL outputs.
- Integration role: central provider for CAMSS, MDSS, video/Venus, GPU, VMEM, SMMU, and MMAGIC interconnect clocks. Probe maps registers, clears two control bits (`0x50d8` bit 31 and `0x5054` bit 15), then registers the whole tree.
- Risks: visible register inconsistency in `fd_ahb_clk` using `0x3ba74`, far beyond the file’s `.max_register = 0xb008`; that looks like a typo or unusable mapping. No explicit PLL programming is done in probe, so the visible code assumes existing PLL register state is sufficient. The opening comment starts `/*x`, harmless syntactically but likely accidental.
- Study notes: this file is heavily descriptor-driven. Start from `mmcc_msm8996_clocks[]` to see the ABI surface, then trace individual root sources. The `CLK_IS_CRITICAL`, `ALWAYS_ON`, and `VOTABLE` flags mark clocks/domains the framework must treat specially.

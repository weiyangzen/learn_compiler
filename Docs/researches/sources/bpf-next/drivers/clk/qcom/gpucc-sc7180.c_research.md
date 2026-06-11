# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sc7180.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sc7180.c`
- Purpose: Minimal GPUCC driver for `qcom,sc7180-gpucc`; mostly GMU/CXO/CX/GX support with a single FABIA PLL.
- Important symbols/config: `gpu_cc_pll1` is the only PLL and is configured in probe to 360 MHz; `gpu_cc_gmu_clk_src` supports only 19.2 MHz and 200 MHz; `cx_gdsc`/`gx_gdsc` are simple VOTABLE/CLAMP_IO domains.
- Dependencies: uses raw wake/sleep mask macros for `gpu_cc_cx_gmu_clk` rather than higher-level helper wrappers.
- Integration role: probe maps registers, configures PLL1, writes recommended GMU wake/sleep bits at `0x1098`, and hands the description to `qcom_cc_really_probe()`.
- Risks/study notes: there are no reset mappings here, so reset control must be elsewhere; the file is a good baseline for the smallest modern Qualcomm GPUCC driver shape.

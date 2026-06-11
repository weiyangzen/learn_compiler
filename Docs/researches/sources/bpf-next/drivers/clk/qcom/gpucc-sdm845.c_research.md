# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sdm845.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sdm845.c`
- Purpose: Minimal SDM845 GPUCC driver with one FABIA PLL, GMU source/branch, CXO branch, and two power domains.
- Important symbols/config: `gpu_cc_pll1_config` is very small (`l`, `alpha` only); wake/sleep settings for `gpu_cc_cx_gmu_clk` are applied directly in probe using CBCR bitfield macros.
- Dependencies: no reset array is present; the block depends only on `clk-alpha-pll`, `clk-branch`, `clk-rcg`, `gdsc`, and `common`.
- Integration role: probe sequence is straightforward: map, configure PLL, program GMU wake/sleep policy, register description.
- Risks/study notes: this is another good baseline file for comparing how later SoCs expanded the same GMU/CXO/GDSC skeleton.

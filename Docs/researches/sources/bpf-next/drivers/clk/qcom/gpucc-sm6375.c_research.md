# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sm6375.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm6375.c`
- Purpose: GPUCC driver for `qcom,sm6375-gpucc`, with dual LUCID PLLs, GX/CX branch clocks, runtime PM in probe, and explicit SNOC DVM parent from DT.
- Important symbols/config: `gpucc_pll0`/`gpucc_pll1` are 532/514 MHz; `gpucc_cx_snoc_dvm_clk` takes its parent from `DT_GCC_GPU_SNOC_DVM_GFX_CLK` rather than an internal RCG; `gpu_gx_gdsc` carries three resets.
- Dependencies: uses runtime PM around mapping/probe; standard Qualcomm CC/GDSC/reset helpers handle the rest.
- Integration role: this file is partly declarative, partly integration glue for an externally provided SNOC DVM clock path.
- Risks/study notes: unlike several peers, probe does not apply extra wake/sleep or force-on tuning; if behavior diverges from sibling SoCs, that omission is one place to inspect.

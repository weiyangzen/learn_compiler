# Research: sources/bpf-next/drivers/clk/qcom/gpucc-qcm2290.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-qcm2290.c`
- Purpose: GPUCC driver for low-end `qcom,qcm2290-gpucc` with runtime-PM-managed probe, one PLL, GX/CX power domains, and a small branch/RCG set.
- Important symbols/config: `gpu_cc_pll0` is a HUAYRA_2290 PLL configured in probe; `gpu_cc_gx_gfx3d_clk_src` carries the performance table up to `1123200000`; `gpu_cx_gdsc`/`gpu_gx_gdsc` describe the two power domains.
- Dependencies: adds PM dependencies absent in many peers: `pm_runtime`, `pm_clock`, `devm_pm_clk_create()`, and `pm_clk_add()` before clock programming.
- Integration role: probe powers the block, programs the PLL, forces `GPU_CC_GX_CXO_CLK` via `regmap_update_bits(regmap, 0x1060, BIT(0), BIT(0))`, then registers clocks with `qcom_cc_really_probe()`.
- Risks/study notes: error handling is weak: after `qcom_cc_really_probe()` failure, the function logs and still returns `0` after `pm_runtime_put_sync()`, so registration failures can be masked; the error text also says “display clock controller,” likely copied from another driver.

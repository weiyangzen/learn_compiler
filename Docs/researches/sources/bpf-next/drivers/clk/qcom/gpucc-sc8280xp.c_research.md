# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sc8280xp.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sc8280xp.c`
- Purpose: GPUCC driver for `qcom,sc8280xp-gpucc`, similar to SC7280 but with two configured PLLs and explicit runtime PM around the whole probe flow.
- Important symbols/config: `gpu_cc_pll0`/`gpu_cc_pll1` use LUCID 5LPE configs; GMU and HUB RCGs mirror other high-end Qualcomm blocks; `gx_gdsc` adds `supply = "vdd-gfx"`.
- Dependencies: requires `pm_runtime`; probe powers the device before `qcom_cc_map()` and drops runtime PM after `qcom_cc_really_probe()`.
- Integration role: this file demonstrates a fully PM-gated registration path, with explicit always-on enables for `GPU_CC_CB_CLK` and `GPU_CC_CXO_CLK`.
- Risks/study notes: mapping failure path manually calls `pm_runtime_put()` before returning; when changing probe flow, preserve the current PM balance.

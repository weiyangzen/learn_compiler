# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sa8775p.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sa8775p.c`
- Purpose: Shared GPUCC driver for `qcom,sa8775p-gpucc` and `qcom,qcs8300-gpucc`, with runtime mutation of clock tables/config depending on compatible.
- Important symbols/config: dual LUCID_EVO PLLs (`gpu_cc_pll0`, `gpu_cc_pll1`), shared FF/GMU/HUB/XO sources, and a large branch set; `gpu_cc_sa8775p_clocks[]` intentionally contains `NULL` entries for `GPU_CC_CX_ACCU_SHIFT_CLK` and `GPU_CC_GX_ACCU_SHIFT_CLK` unless the node is `qcs8300`.
- Dependencies: uses `of_device_is_compatible()` in probe to select alternate PLL0 rate and expose extra clocks.
- Integration role: probe patches data structures in place before PLL configuration and `qcom_cc_really_probe()`, so effective ABI depends on DT compatible, not just compiled code.
- Risks/study notes: consumers must tolerate variant-dependent clock availability; the mutable global `gpu_cc_pll0_config` and `gpu_cc_sa8775p_clocks[]` make review of probe ordering important.

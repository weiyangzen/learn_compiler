# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sm8550.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm8550.c`
- Purpose: GPUCC driver for `qcom,sm8550-gpucc`, using dual LUCID_OLE PLLs and a management-focused clock tree with FF/GMU/HUB/XO/divider branches.
- Important symbols/config: `gpu_cc_pll0`/`gpu_cc_pll1` are configured via `clk_lucid_ole_pll_configure()`; GMU supports 19.2/220/550 MHz; `gpu_cc_sm8550_clocks[]` exposes DEMET/XO/HUB/measurement clocks but no explicit GX GFX3D source.
- Dependencies: standard Qualcomm clock/GDSC/reset helpers; probe force-enables `GPU_CC_CXO_AON_CLK` and `GPU_CC_DEMET_CLK`.
- Integration role: two GDSCs with `RETAIN_FF_ENABLE` model retained state across power transitions; reset map covers ACD, FF, GMU, GX, CX, FAST_HUB, and XO.
- Risks/study notes: as with some recent parts, important always-on behavior is split between modelled clocks and raw CBCR forcing in probe, so functional analysis should include both.

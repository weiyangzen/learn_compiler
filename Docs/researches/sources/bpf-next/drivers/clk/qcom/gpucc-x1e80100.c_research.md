# Research: sources/bpf-next/drivers/clk/qcom/gpucc-x1e80100.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-x1e80100.c`
- Purpose: GPUCC driver for X1E80100 exposing GPU clocks, resets, XO/divider paths, and CX/GX GDSCs.
- Important symbols: mixed PLL topology with `gpu_cc_pll0` as Zonda Ole and `gpu_cc_pll1` as Lucid Ole; `gpu_cc_xo_clk_src`, `gpu_cc_demet_div_clk_src`, and `gpu_cc_xo_div_clk_src` model XO-derived infrastructure clocks in addition to GPU performance sources.
- Dependencies: Qualcomm common clock APIs, DT clock/reset IDs for `qcom,x1e80100-gpucc`, and GDSC helpers.
- Integration role: probe maps registers, programs both PLLs with SoC-specific helpers, force-enables `GPU_CC_CB_CLK` via `qcom_branch_set_clk_en()`, then registers the full descriptor.
- Risks: `gpu_cc_hub_clk_src` reuses `ftbl_gpu_cc_ff_clk_src`, which is fine only if hub and FF share the same valid rates; hard-coded always-enabled CB clock indicates unmodeled hardware dependency that consumers do not express through normal clock APIs.
- Study notes: compared with SM8650, this file exposes more XO-path plumbing and MND gfx3d clocks while still following the same “static clock objects + descriptor + small probe” pattern.

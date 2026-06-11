# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sm8250.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm8250.c`
- Purpose: GPUCC driver for `qcom,sm8250-gpucc`, structurally close to SM8150 but with HLOS1 vote clock exposure and different halt-check policies.
- Important symbols/config: `gpu_cc_pll1` is a LUCID PLL configured to 500 MHz-equivalent settings; `gpu_cc_cx_gmu_clk` wake/sleep policy is programmed directly in probe; reset map includes ACD, GFX3D_AON, GMU, GX, CX, and XO.
- Dependencies: plain Qualcomm CC helpers; no runtime PM or custom driver data.
- Integration role: `gpu_cc_sm8250_clocks[]` is intentionally narrow, exporting only management/always-on clocks rather than a full gfx3d source tree.
- Risks/study notes: lack of GFX3D source definitions means consumers of this block use a different interface split than later parts; avoid assuming uniform clock IDs across SoCs.

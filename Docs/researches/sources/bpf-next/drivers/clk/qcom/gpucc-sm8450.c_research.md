# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sm8450.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm8450.c`
- Purpose: Shared GPUCC driver for `qcom,sm8450-gpucc` and `qcom,sm8475-gpucc`, with variant-specific PLL implementation/config selection at probe time.
- Important symbols/config: base path uses LUCID_EVO PLLs; SM8475 path switches both PLLs to LUCID_OLE register layouts and separate config structs before calling `clk_lucid_ole_pll_configure()`. FF, GMU, HUB, XO, divider, and many GX/CX branches are described.
- Dependencies: standard Qualcomm helpers plus `of_device_is_compatible()` to mutate PLL register tables and choose configuration functions.
- Integration role: `gpu_cc_sm8450_clocks[]` exports a broad ABI surface including FF, DEMET, frequency measurement, MND1X, and HUB clocks; resets also cover GX ACD IROOT.
- Risks/study notes: variant handling mutates global PLL objects in probe; reviewers should verify all later consumers see the intended `regs` table and that no mixed-function path uses the wrong PLL ops/config.

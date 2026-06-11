# Research: sources/bpf-next/drivers/clk/qcom/gpucc-msm8998.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-msm8998.c`
- Purpose: GPUCC driver for `qcom,msm8998-gpucc`, modelling a simpler pre-RCG-heavy block with one PLL, branch clocks, resets, and CX/GX GDSCs.
- Important symbols/config: `gpupll0` is FABIA-based, with `gpupll0_out_even` as the only exposed post-divided output; `gfx3d_clk_src` is fed only from `gpupll0_out_even`; `gpu_gx_gdsc` includes reset/cxcs metadata for GX bring-up.
- Dependencies: uses Qualcomm common clock helpers plus `regmap_write_bits()` in probe for silicon-specific tweaks after `qcom_cc_map()`.
- Integration role: probe performs two direct register writes before `qcom_cc_really_probe()` to keep peripheral logic on and adjust droop detector behavior, so this file is not purely declarative clock data.
- Risks/study notes: the direct writes target `gfx3d_clk.clkr.enable_reg` (`0x1098`) and overload that register for non-enable tuning bits; when auditing bring-up failures, include these side effects, not just the clock tree.

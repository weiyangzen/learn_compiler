# Research: sources/bpf-next/drivers/clk/qcom/camcc-sm8250.c

Source group: `group-001122-79aa4b8a680b`
Grouped report: `Docs/researches/groups/group-001122-79aa4b8a680b_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sm8250.c`

- Purpose: Qualcomm SM8250 CAMCC driver that exposes the camera clock controller as Linux common-clock, reset, and GDSC power-domain objects for `qcom,sm8250-camcc`.
- Important symbols/configuration: five PLLs (`cam_cc_pll0`..`pll4`) with Lucid/Zonda configs, many `clk_rcg2` source generators with hard-coded frequency tables, `clk_branch` gates for leaf clocks, six reset lines, and six GDSCs rooted at `titan_top_gdsc`. `cam_cc_sm8250_clocks[]` is the ABI-facing registry keyed by the dt-binding IDs.
- Dependencies: Linux CCF plus Qualcomm helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`; dt IDs come from `dt-bindings/clock/qcom,camcc-sm8250.h`.
- Integration role: `cam_cc_sm8250_probe()` maps the register block with `qcom_cc_map()`, explicitly programs all PLLs via `clk_lucid_pll_configure()` / `clk_zonda_pll_configure()`, then hands the descriptor to `qcom_cc_really_probe()`. This file is therefore both the register map and the boot-time init sequence for CAMCC.
- Visible design patterns: repeated source/branch pairs per hardware block (`bps`, `ife_*`, `ipe_0`, `jpeg`, `mclk*`, `sbi`); parent maps isolate which PLL outputs each source may select; `cam_cc_sbi_div_clk_src` is a read-only divider layered on top of `cam_cc_ife_0_clk_src`.
- Risks: the driver is heavily table/offset driven, so copy-paste mistakes are hard to spot; fractional `F(...)` divisors such as `1.5` and `7.5` make correctness depend on macro semantics from unseen headers; some sources use `clk_rcg2_ops` while most use `clk_rcg2_shared_ops`, so behavior differences matter; all offsets, halt registers, and reset registers are magic constants with no local validation.
- Study notes: this is the simplest of the three files because it does not use `driver_data`, `use_rpm`, or variant patching in probe. If tracing enable flow, start from `cam_cc_sm8250_desc`, then `cam_cc_sm8250_clocks[]`, then each branch’s parent source, then the corresponding PLL/frequency table.

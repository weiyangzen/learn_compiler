# Research: sources/bpf-next/drivers/clk/qcom/videocc-sm8550.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-sm8550.c`
Purpose: SM8550/SM8650/X1E80100 VideoCC driver with dual OLE PLLs, variant-specific rate tables, optional shift clocks, and metadata-driven common probing.

- Important symbols: three different `freq_tbl` variants for MVS0/MVS1; SM8650 probe path installs shift clocks and XO source entries into `video_cc_sm8550_clocks[]`; `video_cc_sm8550_driver_data.clk_cbcrs` swaps to a different critical-clock table for SM8650.
- Dependencies: QCOM common CC framework, OLE PLL ops, divider/branch/GDSC/reset helpers, OF compatible checks.
- Integration role: central clock controller for multiple related SoCs, with exported clocks conditionally expanded at probe time based on compatible.
- Risks: global mutable arrays/config structs are patched in probe, so multi-instance safety is weak; the source includes `qcom,sm8650-videocc.h` despite the filename being `sm8550`, signaling cross-SoC binding reuse; `VIDEO_CC_XO_CLK_SRC` is initially `NULL`, so users must match the right compatible.
- Study notes: best example here of variant-driven ABI surface changes inside the same driver.

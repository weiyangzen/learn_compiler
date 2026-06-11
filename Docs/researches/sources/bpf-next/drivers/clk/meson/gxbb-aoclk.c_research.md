# Research: sources/bpf-next/drivers/clk/meson/gxbb-aoclk.c

Source group: `group-001114-8b3538680445`
Grouped report: `Docs/researches/groups/group-001114-8b3538680445_research.md`

## `sources/bpf-next/drivers/clk/meson/gxbb-aoclk.c`
Purpose: defines the GXBB always-on clock controller and its reset lines. It models AO-domain gates, the 32 kHz generation chain, RTC/CEC clock selection, and exports them through the common Meson AO probe path.

Important symbols/configuration: AO register offsets (`AO_RTI_*`, `AO_RTC_ALT_*`, `AO_CRT_CLK_CNTL1`); `GXBB_AO_PCLK` macro for AO peripheral gates; the 32 kHz path (`gxbb_ao_cts_oscin -> gxbb_ao_32k_pre -> gxbb_ao_32k_div -> gxbb_ao_32k_sel -> gxbb_ao_32k`); muxes `gxbb_ao_cts_rtc_oscin`, `gxbb_ao_clk81`, `gxbb_ao_cts_cec`; reset bit table `gxbb_ao_reset`; clock index export array `gxbb_ao_hw_clks`; embedded controller descriptor `gxbb_ao_clkc_data`.

Dependencies: `meson-aoclk.h` for the AO probe/reset wrapper, `clk-regmap.h` and `clk-dualdiv.h` for regmap-backed gates/muxes/dividers, DT clock/reset binding headers for exported IDs.

Integration role: this file is mostly declarative topology data; the actual registration happens via `meson_aoclkc_probe` and the OF match entry `"amlogic,meson-gx-aoclkc"`.

Risks: several parents come from firmware names only (`xtal`, `mpeg-clk`, `ext-32k-*`), so DT naming must match; `gxbb_ao_cts_cec` uses a fake `"fixme"` parent to force CCF parent reads, which is a documented workaround and a maintenance hazard; many AO peripheral gates are `CLK_IGNORE_UNUSED`, so incorrect assumptions about consumers may stay hidden.

Study notes: the file is easiest to read as three subgraphs: AO peripheral pclk gates, synthesized 32 kHz generation, and consumer-facing RTC/CEC/clk81 muxes. The reset support is separate metadata consumed by `meson-aoclk.c`.

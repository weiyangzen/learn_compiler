# Research: sources/bpf-next/drivers/clk/rockchip/clk.h

Source group: `group-001170-978eda6c6c4d`
Grouped report: `Docs/researches/groups/group-001170-978eda6c6c4d_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk.h`
Purpose: shared Rockchip clock definitions, register-offset macros, data structures, and table-construction macros.

- Important symbols: `HIWORD_UPDATE()` encodes Rockchip hiword writes; the many `*_CLKSEL_CON`, `*_CLKGATE_CON`, `*_SOFTRST_CON`, and PLL macros encode CRU layouts for multiple SoCs; `struct rockchip_clk_provider`, `struct rockchip_pll_clock`, `struct rockchip_clk_branch`, and `struct rockchip_cpuclk_rate_table` are the core ABI between SoC files and `clk.c`.
- Configuration/mechanics: the macro DSL (`PLL`, `COMPOSITE`, `MUX`, `DIV`, `GATE`, `FACTOR`, `COMPOSITE_FRAC`, etc.) is how SoC files describe trees declaratively.
- Dependencies: kernel clock framework, regmap, device tree, and reset-controller support. The header also exposes SoC-specific reset init entry points such as `rv1126b_rst_init()`.
- Integration role: this header is the contract between the static SoC tables and the generic registration code.
- Risks: correctness depends entirely on hardcoded register layouts and parent ordering. Many macros use compound literals for one-parent arrays; they are fine for static initializers, but this DSL assumes that usage pattern. Sentinel conventions vary (`gate_offset = -1` in most branch macros, but factor registration also treats `0` specially).
- Study notes: read this file first to decode the SoC table files; most of their apparent complexity is macro expansion rather than unique logic.

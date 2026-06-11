# Research: sources/bpf-next/drivers/clk/qcom/gcc-msm8660.c

Source group: `group-001136-1ea951cbf8da`
Grouped report: `Docs/researches/groups/group-001136-1ea951cbf8da_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-msm8660.c`
Purpose: older MSM8660 GCC driver describing PLL8-based clocking, GSBI UART/QUP clocks, GP clocks, SDC/USB/TSIF clocks, bus/interface clocks, and a very large reset map for the SoC.

Important symbols/configuration: `pll8` is the primary programmable PLL and `pll8_vote` is the voted gate used as a parent for most derived clocks. Parent selection is built from `gcc_pxo_pll8_map` and `gcc_pxo_pll8_cxo_map`, with external firmware-named parents `"pxo"`/`"cxo"`. The file heavily uses classic `struct clk_rcg` rather than `clk_rcg2`, reflecting older hardware programming style with explicit `ns_reg`, `md_reg`, `mn`, `p`, and `s` fields. There are repetitive per-instance definitions for `gsbi1..12_uart_src/clk` and `gsbi1..12_qup_src/clk`, then standalone GP, PRNG, SDC, USB, and peripheral HCLK branches. Export tables are `gcc_msm8660_clks[]` and `gcc_msm8660_resets[]`, wrapped by `gcc_msm8660_desc`.

Dependencies/integration role: depends on `common.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `clk-regmap.h`, and `reset.h`, plus DT clock/reset bindings for MSM8660. Unlike newer drivers here, it has no GDSC handling and no extra driver data; integration is a straightforward common-clock-controller registration via `qcom_cc_probe()` and a `core_initcall`.

Risks: the file is highly repetitive, so maintenance risk is mostly copy/paste skew between register offsets, halt bits, and names. A single wrong halt bit or register would likely only break one GSBI/SDC/USB instance and be difficult to notice in review. Parent naming relies on board firmware names (`pxo_board`, `cxo_board`), so DT/clock-provider mismatch would break resolution. Reset coverage is broad and low-level; wrong entries here could affect subsystem restart behavior well beyond clock enablement.

Study notes: the pattern is consistent enough that learning one GSBI UART block explains most of the file: `freq_tbl` -> `clk_rcg` source -> branch gate -> array export. The reset map is effectively an SoC register inventory and is worth scanning separately from the clocks. This file is also a good contrast with newer QCOM GCC drivers: fewer abstractions, no power-domain descriptors, and much more hand-expanded instance data.

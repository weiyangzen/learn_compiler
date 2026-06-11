# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun9i-a80.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun9i-a80.c`
Purpose: top-level CCU driver for the A80 SoC, covering PLLs, interconnect clocks, module clocks, bus gates, resets, and probe-time hardware fixups. Important symbols/config: custom PLL structs for CPU/audio/peripheral/video/GPU/DE/ISP, many mux/div/gate definitions, `sun9i_a80_cpu_pll_fixup()` forcing CPU PLL `P=1`, and probe logic also clearing audio PLL `d1/d2`; `sun9i_a80_ccu_desc` aggregates a very large onecell clock namespace. Dependencies/integration: built entirely on `ccu_*` primitives and exported through `devm_sunxi_ccu_probe`; subordinate blocks like A80 DE/USB consume some of these parents (`de`, `sdram`, `bus-de`, etc.). Risks/study notes: visible code models some hardware approximately rather than fully (`CPU PLL` simplified to multiplier, audio PLL ignores `d1/d2` semantics), `pll_isp_clk` and `pll_periph1_clk` both use offset `0x028` in this view, and `ss_parents` references `"pll-periph"` while this file otherwise defines `pll-periph0`/`pll-periph1`.

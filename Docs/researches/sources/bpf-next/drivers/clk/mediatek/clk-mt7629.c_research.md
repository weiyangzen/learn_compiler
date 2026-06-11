# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7629.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7629.c`
- Purpose: MT7629 main clock driver covering apmixed, infra, topckgen, and pericfg with per-compatible init functions.
- Important symbols/config: Defines PLLs, apmixed gate `main_core_en`, infra gates, top fixed clocks/factors, top/peri muxes, and peripheral gates. `mtk_topckgen_init()` and `mtk_apmixedsys_init()` explicitly `clk_prepare_enable()` critical clocks after registration.
- Dependencies/integration: `clk_mt7629_probe()` dispatches to subsystem-specific init callbacks using `of_device_get_match_data`. Depends on `clk-pll.h`, `clk-cpumux.h`, `clk-gate.h`, `clk-mtk.h`.
- Risks: Explicit enables of `CLK_TOP_AXI_SEL`, `CLK_TOP_MEM_SEL`, `CLK_TOP_DDRPHYCFG_SEL`, `CLK_APMIXED_ARMPLL`, and `CLK_APMIXED_MAIN_CORE_EN` are side effects not mirrored by unregister paths. Some parent arrays are reused in places that merit audit (`msdc50_0_sel` uses `uart_parents` in visible code).
- Study notes: This file mixes pure provider setup with policy decisions about which clocks must be prepared during init.

# Research: sources/bpf-next/drivers/clk/rockchip/clk-cpu.c

Source group: `group-001165-265a2ced814e`
Grouped report: `Docs/researches/groups/group-001165-265a2ced814e_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-cpu.c`
- Purpose: implements Rockchip CPU clocks that coordinate mux/divider changes around PLL rate transitions, including both single-primary-plus-alt-parent and “multi PLL” composite variants.
- Important symbols: `struct rockchip_cpuclk`; rate lookup via `rockchip_get_cpuclk_settings()`; notifier flow through `rockchip_cpuclk_notifier_cb()` and `rockchip_cpuclk_multi_pll_notifier_cb()`; registration APIs `rockchip_clk_register_cpuclk()` and `rockchip_clk_register_cpuclk_multi_pll()`.
- Dependencies/config: Linux CCF notifiers, composite clock helpers, Rockchip-private register metadata from `clk.h`, and direct MMIO writes with caller-provided `spinlock_t`.
- Integration role: helper library used by SoC clock trees to safely change CPU-domain rates while auxiliary dividers and muxes keep CPU clocks within safe bounds during PLL reprogramming.
- Risks: correctness depends on accurate rate tables and register metadata from SoC files. Error paths in composite registration free some helper structures but the registered notifier/rate table ownership is manual and subtle. The multi-PLL path rounds requested rates to 1000 Hz before table lookup.
- Study notes: core design is notifier-driven: parent PLL change triggers PRE/POST callbacks that switch CPU domain to an alternate parent or pre-adjust dividers before the actual PLL move.

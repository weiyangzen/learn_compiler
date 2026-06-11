# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a64.c

Source group: `group-001187-bb28a9e67cbe`
Grouped report: `Docs/researches/groups/group-001187-bb28a9e67cbe_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a64.c`
Main CCU driver for Allwinner A64: it defines the PLLs, bus clocks, module clocks, reset map, `sun50i_a64_ccu_desc`, and the `platform_driver` for `allwinner,sun50i-a64-ccu`. Important symbols are the PLL objects (`pll_cpux_clk`, `pll_audio_base_clk`, `pll_mipi_clk`, etc.), the large `sun50i_a64_ccu_clks` / `sun50i_a64_hw_clks` tables that bind clock instances to dt-binding IDs, and the probe-time fixups that force the audio divider, hardcode the MIPI PLL register, then register CPU PLL/mux notifiers for safe rate changes. Dependencies are the sunxi CCU helper types/macros (`ccu_*`, `SUNXI_CCU_*`) plus dt-binding enums from `ccu-sun50i-a64.h`; study notes/risk points are the many hardware-specific quirks called out in comments: undocumented MMC 2x post-divider, MIPI LDO bits, audio clock name/rate mismatch from hardwiring the divider, and parent-selection constraints for TCON/DSI paths that can blank display output if wrong.

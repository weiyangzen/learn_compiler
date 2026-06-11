# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-h6.c

Source group: `group-001187-bb28a9e67cbe`
Grouped report: `Docs/researches/groups/group-001187-bb28a9e67cbe_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-h6.c`
Main CCU driver for Allwinner H6, covering root PLLs, fixed-factor derivatives, interconnect clocks, peripheral/module clocks, reset maps, and the `allwinner,sun50i-h6-ccu` platform driver. Notable symbols/config are the simplified CPU PLL model (`pll_cpux_clk` as multiplier-only), the probe-time register policy in `sun50i_h6_ccu_probe()` that forces GPU/video/audio/USB/CEC hardware bits into sane states, and the onecell/reset tables that export the modeled clock tree to consumers; CPU rate changes are guarded with a mux notifier. Dependencies are the standard sunxi-ng CCU building blocks plus `ccu-sun50i-h6.h`; main risks are hidden hardware assumptions baked into probe fixups, especially the “mysterious” OHCI source mux, forced HDMI CEC parent, GPU divider stability rules, and hardcoded audio divider values chosen to hit exact sample-rate families.

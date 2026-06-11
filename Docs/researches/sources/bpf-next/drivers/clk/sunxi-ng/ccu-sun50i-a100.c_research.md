# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a100.c

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a100.c`
Main A100 CCU driver, structurally similar to the D1 driver but with different PLL topology and peripheral mix. It models CPU/DDR/peripheral/GPU/video/VE/COM/audio PLLs, root buses, module clocks for storage/serial/audio/USB/display/CSI, large onecell exports, reset mappings, and probe-time hardware conditioning plus clock-change notifiers.

The most important symbols are the PLL register constants and bit definitions, the SDM-enabled PLL descriptions (`pll_com_clk`, `pll_audio_clk`), the fixed-factor derivatives (`osc12M`, `pll_periph*2x`, `pll_video*_{2x,4x}`, `pll_com_audio`), and the probe logic. That probe enables/locks all PLLs, programs a specific SDM pattern for `pll-periph1`, forces video PLL test dividers off, fixes audio PLL `m0/m1`, forces OHCI source bits to a known value, then registers a PLL gate notifier and CPU mux notifier for safe DVFS transitions. Dependencies are Linux MMIO/clk APIs and the sunxi CCU framework; integration role is the primary A100 clock/reset provider exposed through `"allwinner,sun50i-a100-ccu"`. Main risks are hardware-policy assumptions baked into probe-time writes, especially around undocumented or “mysterious” muxes, SDM programming, and critical clocks that must stay stable during parent/rate changes. Study note: the comments around each PLL are the key to understanding what the driver models faithfully versus what it clamps to safe defaults.

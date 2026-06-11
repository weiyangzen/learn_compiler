# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun55i-a523-mcu.c

Source group: `group-001187-bb28a9e67cbe`
Grouped report: `Docs/researches/groups/group-001187-bb28a9e67cbe_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun55i-a523-mcu.c`
MCU-side CCU driver for A523, focused on audio/DSP/MCU-local blocks rather than the main SoC clock tree: it models `pll-audio1`, fixed `/2` and `/5` derivatives, I2S/SPDIF/DMIC/audio-codec clocks, DSP/MCU timers, MCU DMA/MBUS, RISC-V, and associated bus/reset gates. Important configuration uses `clk_parent_data` heavily (`hosc`, `r-ahb`, `r-apb0`, external PLL names), SDM settings for `pll_audio1`, and probe-time register programming that sets PLL enable/LDO/lock bits and forces audio divider fields the generic PLL code does not model. Dependencies are sunxi CCU helpers plus the direct dt-binding headers; study notes/risk points are explicit guesses or BSP-derived facts around DSP parent ordering, PUBSRAM/RISC-V bus parents, and extra TZMA/DSP reset bits, so hardware validation matters if this area is extended.

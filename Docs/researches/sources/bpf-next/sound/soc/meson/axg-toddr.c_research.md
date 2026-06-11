# Research: sources/bpf-next/sound/soc/meson/axg-toddr.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/meson/axg-toddr.c`
Purpose: Frontend capture FIFO driver for AXG-family SoCs, implementing the TODDR capture DAI on top of shared FIFO infrastructure. Important symbols: `axg_toddr_dai_hw_params()` maps physical sample widths into FIFO packing format and MSB/LSB positions, `axg_toddr_dai_startup()` enables `pclk` and forces signed/original-data/single-buffer mode, and G12A-specific prepare/startup hooks add forced pointer reset plus `CTRL0_TODDR_SYNC_CH` to stabilize channel ordering. Dependencies: `axg-fifo.h` shared helpers (`axg_fifo_probe`, PCM ops, `g12a_fifo_pcm_hw_params`), `clk`, `regmap`, and ASoC DAPM for input-source muxing. Integration role: DT-selected match data swaps component/DAI variants and threshold field locations for AXG, G12A, and SM1 while reusing one platform driver. Risks/study notes: hardware behavior differs materially by SoC; the comments indicate channel misalignment bugs without G12A sync handling, and SM1 moves source select and threshold field widths into different registers.

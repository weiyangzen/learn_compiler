# Research: sources/bpf-next/sound/soc/spacemit/k1_i2s.c

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/spacemit/k1_i2s.c`
- Purpose: SpacemiT K1 I2S/DSP_A/DSP_B controller driver with clock programming, reset control, DMAengine integration, and format-dependent stream constraints.
- Important symbols/config: `spacemit_i2s_startup()` constrains channels/format based on `dai_fmt`; `spacemit_i2s_hw_params()` sets data width, DMA burst/width, and `bclk`/`sspa_clk` rates; `started_count` reference-counts shared enable state across triggers.
- Dependencies/integration/risks: depends on four clocks (`sysclk`, `bclk`, `sspa_bus`, `sspa`), a reset line, MMIO, and DMA names in DT to decide capture/playback presence. Visible risks: runtime `snd_pcm_hardware.rate_max` says 192 kHz while the advertised rate bitmask only includes 8/16/48 kHz, and `started_count` is unprotected shared state for concurrent streams.

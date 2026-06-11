# Research: sources/bpf-next/sound/soc/sunxi/sun4i-spdif.c

Source group: `group-004395-b9ef5f9504aa`
Grouped report: `Docs/researches/groups/group-004395-b9ef5f9504aa_research.md`

## `sources/bpf-next/sound/soc/sunxi/sun4i-spdif.c`
Purpose: Allwinner S/PDIF transmit driver for several SoCs, with IEC958 status controls, DMA playback hookup, clock/rate programming, and runtime PM.

Important symbols/configuration: `struct sun4i_spdif_dev` keeps clocks, reset, regmap, per-device DAI driver copy, DMA config, quirks, and a spinlock protecting IEC958 status register updates. `sun4i_spdif_configure()` does reset/FIFO init; `sun4i_spdif_hw_params()` chooses sample-width mode, non-audio/raw mode for 4-channel input, derives module clock rate and TX ratio, and writes `TXCFG`. IEC958 userspace controls are implemented by `sun4i_spdif_get_status*` and `sun4i_spdif_set_status()`, backed by `TXCHSTA0/1`.

Dependencies: ALSA SoC, DMAEngine PCM, regmap, clk/reset/runtime PM, OF match data, and `sound/asoundef.h` for IEC958 flags.

Integration role: exports a playback-only CPU DAI and PCM DMA interface for the hardware S/PDIF block. The quirks structure handles FIFO-offset and clock-tree differences, including split TX clock naming on A523.

Risks: capture is explicitly rejected even though the register map includes RX-related definitions; this file is TX-focused only. Rate support depends on exact fixed master-clock families and a quirk-specific `mclk_multiplier`; unsupported sample rates or odd clock trees fail. `sun4i_spdif_set_status()` directly rewrites channel-status registers and toggles NONAUDIO based on status bits, so userspace control changes can materially alter stream semantics.

Study notes: most of the visible RX register definitions are unused here; the active path is much narrower. The interesting SoC difference is clocking: H3 multiplies the internal clock target by 4, and A523 uses a separate TX clock name.

# Research: sources/bpf-next/sound/soc/renesas/fsi.c

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/renesas/fsi.c`
- Purpose: large driver for Renesas SH FSI/FSI2 serial audio blocks, supporting PIO and optional DMA playback, multiple clocking modes, SPDIF mode, and ALSA PCM/DAl integration.
- Key symbols: `struct fsi_priv`, `struct fsi_stream`, `struct fsi_clk`, `struct fsi_master`; handler abstraction `struct fsi_stream_handler` switches between PIO and DMA implementations; key public DAI ops are `startup`, `trigger`, `set_fmt`, `hw_params`.
- Integration: probe builds one `fsi_master` with ports A/B, parses OF/platform flags into per-port capabilities, requests a shared IRQ, then registers two DAIs (`fsia-dai`, `fsib-dai`) plus a PCM component.
- Dependencies: heavy direct register programming, runtime PM, DMAEngine or SuperH DMA API, OF match data distinguishing FSI1 vs FSI2 core layouts, `sound/sh_fsi.h` platform flags.
- Risks / study notes: only playback gets DMA handler promotion (`info->tx_id`); many operations depend on manual clock/divider search and hardware-specific assumptions; suspend/resume restarts active streams based on in-memory state, so state corruption would be painful.

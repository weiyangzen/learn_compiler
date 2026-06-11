# Research: sources/bpf-next/sound/isa/sb/jazz16.c

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/sb/jazz16.c`
- Purpose: ALSA ISA driver for Media Vision Jazz16 cards, built around SB8 DSP compatibility plus board-specific configuration commands.
- Important symbols: `jazz16_configure_ports()`, `jazz16_detect_board()`, `jazz16_configure_board()`, `snd_jazz16_match()/probe()`, suspend/resume hooks.
- Important configuration: module params for SB base, MPU port/IRQ, 8-bit and 16-bit DMA; board/DSP commands like `SB_DSP_GET_JAZZ_BRD_REV` and `SB_JAZZ16_SET_DMAINTR`.
- Dependencies: ALSA SB DSP/mixer APIs, MPU401, OPL3, ISA legacy resource helpers.
- Integration role: probes/configures the Jazz16 board, instantiates SB8 PCM+mixer, optional OPL3, and optional MPU-401, then registers the card.
- Risks: probe logic temporarily pokes global port `0x201` to reconfigure board ports, which is intrusive and timing-based. `snd_sbdsp_create()` is called with `irq[dev]`, `dma8[dev]`, `dma16[dev]` rather than the auto-resolved `xirq`/`xdma*`, so auto-allocation and actual create-time parameters need careful review.
- Study notes: this is not a generic SB driver; the Jazz16-specific pre-probe configuration is the main distinction.

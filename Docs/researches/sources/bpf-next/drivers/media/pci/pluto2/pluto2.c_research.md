# Research: sources/bpf-next/drivers/media/pci/pluto2/pluto2.c

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/pluto2/pluto2.c`
- Purpose: full Pluto2 PCI DVB-T driver: MMIO register programming, DMA handling, bit-banged I2C, frontend/tuner setup, DVB demux registration, and PCI probe/remove.
- Important symbols/config: register map (`REG_*`, `TSCR_*`, `SLCS_*`, PID filter bits), `struct pluto`, DMA constants (`TS_DMA_PACKETS`, `TS_DMA_BYTES`), I2C GPIO helpers, feed management (`pluto_start_feed()`/`pluto_stop_feed()`), DMA completion path `pluto_dma_end()`, frontend attach using `tda10046_attach()`, and tuner callback `lg_tdtpe001p_tuner_set_params()`.
- Dependencies/integration: depends on DVB core/demux/net, `i2c-algo-bit`, and `tda1004x`. PCI probe sets up IRQs, DMA mapping, I2C bus, DVB adapter, demux frontends, and the frontend.
- Risks/study notes: the DMA path carries several explicit hardware workarounds for bogus packet counts and interrupt storms; `pluto_hw_init()` ignores the return of `pluto_dma_map()`; PID hardware filtering is limited to 8 filters plus a full-TS fallback.

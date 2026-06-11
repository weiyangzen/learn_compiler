# Research: sources/bpf-next/include/linux/dma/mxs-dma.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma/mxs-dma.h`
Purpose: small helper header for the MXS DMA engine, mainly for PIO-style transfers over the DMAEngine API.

Important symbols: `MXS_DMA_CTRL_WAIT4END`, `MXS_DMA_CTRL_WAIT4RDY`, and `mxs_dmaengine_prep_pio()`. Dependency is DMAEngine.

Integration role: callers can prepare a PIO descriptor by passing PIO words through the `dmaengine_prep_slave_sg()` path with `DMA_TRANS_NONE`, without doing the unsafe cast themselves. Risk: the helper still relies on reinterpret-casting a `u32 *` as a `struct scatterlist *`, so the abstraction documents an unconventional API contract rather than eliminating it.

Study notes: the comment is the real value here; it explains a non-obvious calling convention.

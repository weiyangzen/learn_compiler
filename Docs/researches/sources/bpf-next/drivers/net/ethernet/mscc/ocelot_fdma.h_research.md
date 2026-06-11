# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_fdma.h

Source group: `group-002599-37462a21dcdc`
Grouped report: `Docs/researches/groups/group-002599-37462a21dcdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_fdma.h`
- Purpose: FDMA register definitions, descriptor format, ring/buffer structures, and public FDMA entry points.
- Important symbols/config: channel/register macros (`MSCC_FDMA_*`), ring sizes (`RX 512`, `TX 128`), timeout `OCELOT_FDMA_CH_SAFE_TIMEOUT_US`, half-page RX buffer sizing (`OCELOT_FDMA_RX_SIZE`, `OCELOT_FDMA_RXB_SIZE`, `OCELOT_FDMA_SKBFRAG_SIZE`).
- Dependencies/integration: includes `ocelot.h`; exported API is consumed by `ocelot_net.c` and implemented in `ocelot_fdma.c`.
- ABI/tooling notes: `struct ocelot_fdma_dcb` is `__packed` and therefore hardware-facing; `DEFINE_DMA_UNMAP_ADDR` is used in TX buffers for safe unmap bookkeeping.
- Risks/study notes: comments on `struct ocelot_fdma_rx_ring` still say “TX ring description”; sizing macros assume a page can be split into exactly two reusable RX halves.

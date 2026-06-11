# Research: sources/bpf-next/drivers/net/ethernet/apple/macmace.c

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/apple/macmace.c`
- Purpose: Macintosh 68k onboard MACE driver using PSC DMA instead of DBDMA. It adapts the MACE programming model to fixed MMIO addresses and PSC RX/TX engines.
- Important symbols: `struct mace_data` tracks fixed MACE base, coherent TX/RX rings, PSC DMA slot state, and chip revision; `mace_load_rxdma_base`, `mace_rxdma_reset`, `mace_txdma_reset`, `mace_dma_intr` are PSC-specific; `struct mace_frame` documents the DMA frame layout.
- Dependencies/integration: depends on `mace.h`, Mac68k PSC helpers (`psc_write_*`, `psc_read_*`), fixed hardware constants `MACE_BASE`/`MACE_PROM`, coherent DMA allocation, and Linux platform-driver/netdev APIs.
- Risks: `mace_close()` disables hardware but does not free IRQs or coherent DMA buffers allocated in `mace_open()`, so repeated open/close leaks resources until device removal; `mace_set_multicast()` restores the old `maccc` value at the end, which discards a newly requested PROMISC bit; many PSC control values are magic constants with little local explanation.

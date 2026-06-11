# Research: sources/bpf-next/drivers/mtd/hyperbus/hbmc-am654.c

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/hyperbus/hbmc-am654.c`
- Purpose: TI AM654 HyperBus controller driver that registers one child HyperFlash device and optionally accelerates reads with DMA.
- Important symbols: `am654_hbmc_calibrate()` enters CFI query mode repeatedly to validate timing; `am654_hbmc_dma_read()` uses a memcpy DMA channel for mapped readbacks when destination memory is DMA-safe; `am654_hbmc_read()` falls back to `memcpy_fromio()` for small or non-DMAable reads; probe handles optional mux switching, maps the child resource, requests DMA, and calls `hyperbus_register_device()`.
- Dependencies: HyperBus framework, CFI helpers, DMAengine, mux framework, platform/OF resource parsing.
- Integration role: Supplies controller ops (`calibrate`, `copy_from`) and a mapped window so the generic HyperBus core can probe/register a HyperFlash MTD.
- Risks/study notes: DMA path rejects stack destinations and invalid virtual addresses, so callers may see silent CPU-copy fallback; only the first child node is used; mux selection must be undone on remove/error paths, which this driver handles explicitly.

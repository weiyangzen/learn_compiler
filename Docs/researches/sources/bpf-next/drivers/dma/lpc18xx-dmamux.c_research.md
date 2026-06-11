# Research: sources/bpf-next/drivers/dma/lpc18xx-dmamux.c

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/lpc18xx-dmamux.c`
- Purpose: DMA router for LPC18xx/43xx, programming a syscon-backed mux before forwarding requests to a downstream DMA master.
- Important symbols/configuration: CREG offset `LPC18XX_CREG_DMAMUX`; routing data `lpc18xx_dmamux_data`; reserve/free callbacks `lpc18xx_dmamux_reserve` and `lpc18xx_dmamux_free`; OF router registration via `of_dma_router_register`.
- Dependencies/integration/risk/study notes: depends on syscon/regmap and a `dma-masters` phandle; integration rewrites the incoming OF DMA args from three cells to the downstream master’s two-cell form; risk is low but concurrency around `busy` state is central since one mux slot can only back one active route.

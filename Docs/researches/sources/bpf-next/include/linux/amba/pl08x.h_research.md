# Research: sources/bpf-next/include/linux/amba/pl08x.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/amba/pl08x.h`
- Purpose: platform-facing contract for the ARM PrimeCell PL08x DMA driver; board code describes slave DMA channels, memcpy tuning, and mux/signal allocation hooks.
- Important symbols: `struct pl08x_channel_data` names DMA endpoints and fixed/muxed signal ranges; `struct pl08x_platform_data` supplies channel table, memcpy burst/bus width, LLI/memory bus masks, and `get_xfer_signal` / `put_xfer_signal` callbacks. `PL08X_AHB1/2`, `enum pl08x_burst_size`, and `enum pl08x_bus_width` are configuration enums.
- Dependencies/integration: depends on DMAEngine types (`struct dma_chan`, `struct dma_slave_map`) and platform code providing physical addresses / signal muxing policy. `pl08x_filter_id()` is only live under `CONFIG_AMBA_PL08X`.
- Risks/study notes: wrong `min_signal`/`max_signal` or `periph_buses` values will misroute or serialize transfers unexpectedly; the header is declarative only, so actual semantics depend on the driver honoring these fields consistently.

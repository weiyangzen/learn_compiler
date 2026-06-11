# Research: sources/bpf-next/drivers/dma/dw/rzn1-dmamux.c

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/dw/rzn1-dmamux.c`
- Purpose: OF DMA router for Renesas RZ/N1 DMAMUX; translates a 6-cell DT spec into a selected DMA master and a sysctrl-programmed mux route.
- Important symbols: `RNZ1_DMAMUX_NCELLS`, `RZN1_DMAMUX_MAX_LINES`, `struct rzn1_dmamux_data`, `rzn1_dmamux_route_allocate()`, `rzn1_dmamux_free()`, `of_dma_router_register()`.
- Dependencies/integration: depends on `dma_router`, OF phandle parsing, platform-driver lifecycle, and `r9a06g032_sysctrl_set_dmamux()` to program SoC mux bits. It rewrites `dma_spec->np` to the chosen `"dma-masters"` target and returns per-route state for later unmap.
- Risks/study notes: `used_chans` bitmap is only `2 * RZN1_DMAMUX_LINES_PER_CTLR` bits (32), while the code accepts `req_idx < 64`; `test_and_set_bit()`/`clear_bit()` on indices 32-63 would overrun the bitmap. Also note the route allocator mutates `dma_spec->args_count` in place and assumes last two DT args are mux-only metadata.

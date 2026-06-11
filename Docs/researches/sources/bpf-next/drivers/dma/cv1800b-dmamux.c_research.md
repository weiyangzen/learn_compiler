# Research: sources/bpf-next/drivers/dma/cv1800b-dmamux.c

Source group: `group-001260-c0a3cf1e91d6`
Grouped report: `Docs/researches/groups/group-001260-c0a3cf1e91d6_research.md`

## `sources/bpf-next/drivers/dma/cv1800b-dmamux.c`
- Purpose: DT DMA router for Sophgo CV1800/SG2000 DMAMUX, assigning peripheral request IDs and interrupt routing to physical DMA channels.
- Key symbols/config: `cv1800_dmamux_data` contains a `dma_router`, syscon `regmap`, lock, free/reserved lockless lists, and a bitmap of mapped peripherals; macros encode channel remap registers and per-CPU interrupt mux bits; `cv1800_dmamux_route_allocate()` validates `<devid, cpuid>`, grabs/records a channel, rewrites the client DMA spec to one cell, and programs syscon registers.
- Dependencies/integration/risk: integrates through `of_dma_router_register()` and a parent syscon regmap; the code is ABI-sensitive to register bit packing and DT `dma-masters`; the visible risk is lifecycle handling in `cv1800_dmamux_free()` because it clears hardware state but does not obviously clear `mapped_peripherals` or move the map back to `free_maps`, so channel reuse semantics deserve close scrutiny.

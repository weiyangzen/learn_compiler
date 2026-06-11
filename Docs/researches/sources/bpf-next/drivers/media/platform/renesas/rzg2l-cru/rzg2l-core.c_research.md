# Research: sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-core.c

Source group: `group-002203-94bf06f6a6f9`
Grouped report: `Docs/researches/groups/group-002203-94bf06f6a6f9_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-core.c`
- Purpose: top-level CRU probe/remove path, SoC-specific register map selection, media-device setup, and async binding to upstream CSI-2.
- Important symbols: `struct rzg2l_cru_info` instances (`rzg2l_cru_info`, `rzg3e_cru_info`) carry register offsets, max dimensions, IRQ handlers, and interrupt/FIFO callbacks; notifier callbacks bind `cru->csi.subdev` and create immutable media links.
- Dependencies/integration: depends on DMA/video/IP helpers declared in `rzg2l-cru.h`; uses MC + async notifier frameworks, runtime PM, reset/clock handles, and OF graph endpoint 1/0 as the CSI-2 input.
- Risks: media registration is staged across notifier completion, so failures after partial registration can leave multiple subsystems to unwind; `rzg2l_cru_mc_parse_of()` returns `0` when no endpoint exists, meaning probe can continue without an upstream link until later logic notices it.
- Study notes: this file defines the device topology more than the streaming logic; understand it alongside `rzg2l-cru.h` before reading DMA/video code.

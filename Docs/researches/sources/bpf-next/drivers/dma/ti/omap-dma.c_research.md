# Research: sources/bpf-next/drivers/dma/ti/omap-dma.c

Source group: `group-001274-3d53fee17b98`
Grouped report: `Docs/researches/groups/group-001274-3d53fee17b98_research.md`

## `sources/bpf-next/drivers/dma/ti/omap-dma.c`
- Purpose: dmaengine driver for older TI OMAP sDMA hardware, supporting slave SG, cyclic, memcpy, and interleaved transfers across OMAP1 through OMAP4-era variants.
- Core model: `struct omap_dmadev` tracks register map, SoC quirks/config, logical-channel allocation, IRQ state, descriptor pool, PM notifiers, and channel-to-LCH mapping; `struct omap_chan` holds per-request state; `struct omap_desc` plus `struct omap_sg` model transfer programming and optional linked-list descriptors.
- Important symbols/configuration: large register/bitfield enum for CCR/CSDP/CICR/etc.; linked-list type-2 descriptor support via `omap_type2_desc`; `omap_dma_alloc_chan_resources()`, `omap_dma_start_desc()`, `omap_dma_stop()`, `omap_dma_tx_status()`, and probe/remove paths with OF match data (`omap2420_data` … `omap4_data`).
- Dependencies: `virt-dma`, OMAP platform data / register maps, OF DMA registration, CPU PM notifiers, DMA pools for LL descriptors, and legacy OMAP DMA APIs when the controller runs in “legacy” mode.
- Integration role: a separate non-K3 DMA provider in the same subsystem. It registers a dmaengine device, optionally registers as an OF DMA controller, and maps requested DMA signals onto hardware logical channels.
- Risks: heavy SoC/errata branching makes behavior highly configuration-dependent. Pause/resume semantics are intentionally asymmetric because MEM_TO_DEV pause can lose data; residue reporting depends on hardware position registers and includes erratum-specific rereads. Linked-list mode is opportunistic and falls back if descriptor-pool allocation fails.
- Study notes: the execution model is simpler than K3 UDMA: one active descriptor per channel, optional LL chaining, and interrupt-driven advancement through SG entries. `omap_dma_probe()` plus `omap_dma_prep_slave_sg()` and `omap_dma_callback()` give the quickest path to understanding runtime flow.

# Research: sources/bpf-next/drivers/dma/ti/k3-udma.c

Source group: `group-001274-3d53fee17b98`
Grouped report: `Docs/researches/groups/group-001274-3d53fee17b98_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-udma.c`
- Purpose: full dmaengine driver for TI K3 UDMA, BCDMA, and PKTDMA, covering slave transfers, cyclic mode, memcpy, packet/TR descriptor construction, resource allocation, TI-SCI configuration, IRQ handling, and PM restore.
- Core model: `struct udma_dev` owns MMRs, TI-SCI state, ringacc, resource bitmaps, channel arrays, and RX flush descriptors; `struct udma_chan` is the dmaengine-visible channel with resource bindings (`tchan`, `rchan`, `rflow`), descriptor state, PSI-L pairing, IRQs, and per-transfer configuration.
- Important symbols/configuration: DMA type enum (`DMA_TYPE_UDMA/BCDMA/PKTDMA`), SoC match tables and OES offsets, resource setup helpers (`*_setup_resources()`), channel allocators (`udma_alloc_chan_resources`, `bcdma_alloc_chan_resources`, `pktdma_alloc_chan_resources`), descriptor builders (`udma_prep_slave_sg_*`, `udma_prep_dma_cyclic_*`, `udma_prep_dma_memcpy`), and runtime state helpers (`udma_start`, `udma_stop`, `udma_reset_chan`, `udma_tx_status`).
- Dependencies: `virt-dma`, K3 ringacc, TI SCI RM/PSI-L/MSI, K3 event router, CPPI5 descriptor library, OF DMA translation, SoC family matching, and PSI-L endpoint config from `k3-psil-priv.h`.
- Integration role: this is the primary provider of DMA channels to DT consumers via `of_dma_controller_register()`. It also provides the internal/exported low-level control plane that the glue layer uses, including the `#include "k3-udma-private.c"` symbol block at file end.
- Notable behavior: resource ownership is bitmap-based; UDMA and BCDMA can do TR mode and memcpy, PKTDMA is packet-only and allocates per-channel descriptor pools; PSI-L pairing is explicit; channel/ring IRQ routing differs by DMA type; RX teardown uses a prebuilt flush descriptor to drain stale incoming data.
- Risks: this file has a dense multi-state lifecycle with many type-specific branches. A visible sharp edge is `udma_tisci_rx_channel_config()` returning `0` even if `rx_flow_cfg()` fails, which can report success on a partially configured RX path. Other fragility points are teardown/reset ordering, resource bitmap correctness, and subtle PDMA static-TR rules.
- Study notes: start with `udma_probe()` and `setup_resources()` to understand hardware discovery, then follow one channel path through `udma_dma_filter_fn()` -> `*_alloc_chan_resources()` -> `udma_prep_*()` -> IRQ handlers. Packet mode and TR mode are substantially different codepaths despite sharing the same `udma_chan`.

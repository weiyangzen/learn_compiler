# Research: sources/bpf-next/drivers/dma/ti/k3-udma.h

Source group: `group-001274-3d53fee17b98`
Grouped report: `Docs/researches/groups/group-001274-3d53fee17b98_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-udma.h`
- Purpose: private/shared register map and helper API for the K3 UDMA family driver and its glue layer.
- Important definitions: global/channel runtime register offsets, CAP register decoders, `UDMA_CHAN_RT_CTL_*` and `UDMA_PEER_RT_EN_*` bitfields, PDMA static-TR XY/Z encodings, and `K3_ADDRESS_ASEL_SHIFT` for embedding ASEL into 48-bit-plus DMA addresses.
- Important types: opaque forward declarations for `udma_dev`, `udma_tchan`, `udma_rchan`, `udma_rflow`; `enum udma_rm_range`; `struct udma_tisci_rm` bundling TI-SCI handles, ops tables, device IDs, and resource-range metadata.
- Integration role: acts as the contract between the core driver and `k3-udma-glue.c`, exposing low-level “xudma” functions for raw resource access, PSI-L pairing, runtime register IO, flow allocation, and PKTDMA IRQ lookup.
- Dependencies: TI SCI protocol types and external ringacc/device-tree consumers that include this header through the driver’s internal stack.
- Risks: the header intentionally exposes internal resource objects and direct runtime register access, so callers can bypass higher-level invariants. The ASEL/address-space encoding is also hardware-specific and assumed to live at bit 48.
- Study notes: this file is small but central: nearly every exported glue helper maps back to one declaration here, and most register/mask names correspond directly to reads/writes in `k3-udma.c` and `k3-udma-glue.c`.

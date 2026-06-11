# Research: sources/bpf-next/drivers/media/platform/ti/vpe/vpdma_priv.h

Source group: `group-002223-6165a0a38da3`
Grouped report: `Docs/researches/groups/group-002223-6165a0a38da3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/vpe/vpdma_priv.h`
- Purpose: private register map and descriptor wire-format definitions for VPDMA, including packet structs (`vpdma_dtd`, `vpdma_cfd`, `vpdma_ctd`) and all bitfield pack/unpack helpers.
- Important symbols/configuration: register offsets for list control, interrupts, max-size registers, and VIP/VPE client CSTAT space; data-type constants (`DATA_TYPE_*`) encode the hardware’s byte-order expectations; inline helpers like `dtd_pkt_ctl`, `cfd_pkt_payload_len`, and `ctd_type_source_ctl` are the real serialization ABI.
- Dependencies/integration: `vpdma.c` builds all descriptors through these helpers, while VIP/VPE rely on the resulting packet formats indirectly; channel-number constants connect VIP/VPE logical ports to VPDMA hardware channels.
- Risks/study notes: this file is hardware-contract critical, so even small mask/shift mistakes corrupt DMA programming; RAW formats are intentionally aliased onto `DATA_TYPE_CBY422`, which is subtle but central to VIP RAW capture behavior.

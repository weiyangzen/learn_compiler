# Research: sources/bpf-next/drivers/scsi/fnic/wq_enet_desc.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/wq_enet_desc.h`
Purpose: descriptor codec for Ethernet work-queue entries, including offload metadata. Important symbols: `struct wq_enet_desc`, field masks/shifts for length/MSS/header/offload flags/VLAN, offload-mode constants, and `wq_enet_desc_enc()` / `wq_enet_desc_dec()`. Dependencies/integration: used by transmit-side queue producers to encode DMA address, segmentation, checksum, FCoE encapsulation, and VLAN insertion. Risks/study notes: this is hardware-facing packed ABI; helpers silently mask values, so overflow or unsupported offload combinations must be caught by callers.

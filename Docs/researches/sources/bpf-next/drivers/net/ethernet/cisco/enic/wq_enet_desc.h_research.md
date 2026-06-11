# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/wq_enet_desc.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/wq_enet_desc.h`
Purpose: wire-format definition and encoder/decoder for 16-byte ENIC transmit descriptors.
Important symbols/configuration: `struct wq_enet_desc` fields for address, length, MSS/loopback, header-length/flags, VLAN tag. Bit definitions cover offload mode, EOP, CQ entry generation, FCoE encap, VLAN insert. `wq_enet_desc_enc()` and `_dec()` perform exact packing/unpacking.
Dependencies/integration: used by `enic_queue_wq_desc_*()` and therefore by the TX path; must match hardware DMA ABI.
Risks: multiple semantics share packed fields; mistakes in offload mode or `mss/header_length` pairing would corrupt TX offload behavior.
Study notes: this header is the TX descriptor contract; offload mode constants map directly to checksum/TSO helper variants in `enic_res.h`.

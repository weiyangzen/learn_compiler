# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_tx.h

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_tx.h`
- Purpose: transmit-side ABI/types: hardware SG layout, software Tx buffer tracking, queue state/stat structs, instruction header bitfields, offload flags, metadata header, and 64-byte hardware Tx descriptor format.
- Important symbols: `struct octep_vf_tx_sglist_desc` packs four lengths plus four DMA pointers; `OCTEP_VF_SGLIST_ENTRIES_PER_PKT` sizes per-packet SG storage; `struct octep_vf_iq` holds ring indices/registers/state; `struct octep_vf_instr_hdr`, `struct tx_mdata`, and `struct octep_vf_tx_desc_hw` define what hardware consumes.
- Dependencies/integration/risk: used by Tx producer/completion code and must exactly match device expectations; `static_assert`s protect structure sizes but not bitfield endianness/layout subtleties. Study note: `fsz`, `gsz`, and `gather` are the key instruction-header fields to trace in any send path.

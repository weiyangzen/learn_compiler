# Research: sources/bpf-next/drivers/net/ethernet/google/gve/gve_desc.h

Source group: `group-002460-e8b2f7e59255`
Grouped report: `Docs/researches/groups/group-002460-e8b2f7e59255_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_desc.h`
- Purpose: ABI-facing legacy/GQI transmit and receive descriptor layout definitions plus helper flags/macros.
- Important symbols: `struct gve_tx_pkt_desc`, `gve_tx_mtd_desc`, `gve_tx_seg_desc`, `struct gve_rx_desc`, and `union gve_rx_data_slot`; `static_assert(sizeof(struct gve_rx_desc) == 64)` guards wire format.
- Configuration/constants: TX descriptor type/flag macros (`GVE_TXD_*`, `GVE_TXF_*`), RX padding rule `GVE_RX_PAD == 2`, RX flag encodings (`GVE_RXF_*`), IRQ bits (`GVE_IRQ_*`).
- Integration role: used by `gve_tx.c` and `gve_rx.c` to build/parse descriptors, decide checksum/RSS handling, and manage GQI interrupt acknowledge/mask writes.
- Risks/study notes: all fields are endian-qualified (`__be*`), so call sites must convert consistently; `flags_seq` packs both flags and 3-bit sequence number, and helper `gve_next_seqno` wraps 1..7 rather than 0..7.

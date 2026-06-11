# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_eth_io_defs.h

Source group: `group-002385-5752d34e8874`
Grouped report: `Docs/researches/groups/group-002385-5752d34e8874_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_eth_io_defs.h`
- Purpose: ABI-like ENA Ethernet queue/descriptor layout definitions shared with device firmware/hardware.
- Important symbols: protocol enums (`ena_eth_io_l3_proto_index`, `ena_eth_io_l4_proto_index`), wire-format descriptor structs (`ena_eth_io_tx_desc`, `ena_eth_io_tx_meta_desc`, `ena_eth_io_rx_desc`, completion descriptors), and exhaustive bitfield masks/shifts for encoding/decoding.
- Dependencies: depends on kernel bit macros like `BIT()` and `GENMASK()`; otherwise intentionally self-contained and structure-layout-centric.
- Integration role: this header is the contract behind queue submission/completion code in `ena_com` and the higher driver layers; LLQ/header sizing in other files is derived from `sizeof(struct ena_eth_io_tx_desc)`.
- Risks: any struct packing/layout drift would break hardware compatibility; many comments say MBZ/MBO, so software must preserve reserved-bit rules; protocol/checksum semantics are split across descriptor bits and metadata descriptors.
- Study notes: treat this as the canonical descriptor spec. The most useful pieces for reading the driver are TX `len_ctrl`/`meta_ctrl`, RX completion `status`, and interrupt/NUMA register encodings.

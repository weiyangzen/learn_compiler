# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_enet.h

Source group: `group-002465-eaf80bd85706`
Grouped report: `Docs/researches/groups/group-002465-eaf80bd85706_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_enet.h`
- Purpose: shared NIC-private definitions for the HNS3 Ethernet driver. It defines descriptor layouts, ring/vector/private structures, hardware register offsets, bitfields, state flags, queue limits, and helper APIs consumed by `hns3_enet.c` and ethtool/trace code.
- Important symbols/configuration: `enum hns3_nic_state` tracks runtime flags such as reset, init, down, HW TX checksum enable, RX advanced layout enable, and TX push enable; register macros like `HNS3_RING_*` and `HNS3_VECTOR_*` describe queue/vector MMIO layout; TX/RX descriptor bitfields define the hardware ABI the driver writes and parses.
- ABI/binary-tooling relevance: `struct __packed hns3_desc` is the core on-wire/in-memory descriptor contract with the device, split into TX and RX unions. Related enums (`hns3_pkt_l3t_type`, `hns3_pkt_l4t_type`, `hns3_pkt_ol4type`, etc.) and bit positions must stay synchronized with firmware/hardware behavior.
- Core runtime structs: `hns3_desc_cb` tracks per-descriptor DMA/buffer ownership; `ring_stats` enumerates TX/RX error and performance counters; `hns3_tx_spare` models the TX bounce/SG staging buffer; `hns3_enet_ring` and `hns3_enet_tqp_vector` are the main per-queue and per-interrupt objects; `hns3_nic_priv` is the netdev private root.
- Dependencies/integration: includes DIM, VLAN, page-pool, memory barrier, and `hnae3.h`; forward declares IP header types used by unions `l3_hdr_info` and `l4_hdr_info`; exposes helper macros for converting `net_device`/ring/handle relationships and DMA direction.
- Helper behavior: inline helpers like `ring_space()`, `hns3_tqp_read_reg()`, `hns3_nic_resetting()`, `hns3_page_order()`, and stat update macros encode concurrency and buffer-size assumptions shared across the driver.
- Risks: bitfield macros and `struct hns3_desc` packing are highly sensitive to accidental edits; `ring_space()` documents an acquire/release pairing that must match the implementation; ring union fields overlay TX/RX-only members, so misuse across ring type boundaries would be subtle and dangerous.
- Study notes: this header is the best map of driver vocabulary. Read it first to understand queue state, descriptor semantics, and which parts of the `.c` file are pure policy versus hardware contract.

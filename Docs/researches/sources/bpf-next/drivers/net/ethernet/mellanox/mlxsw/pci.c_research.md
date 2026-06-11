# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/pci.c

Source group: `group-002578-192f167af754`
Grouped report: `Docs/researches/groups/group-002578-192f167af754_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/pci.c`
- Purpose: full mlxsw PCI transport/backend implementing device reset, firmware/config resource negotiation, DMA mailbox commands, async TX/RX queues, MSI-X event handling, timestamp extraction, and packet I/O integration with the core.
- Important symbols: `struct mlxsw_pci` is the transport root; `struct mlxsw_pci_queue` and `struct mlxsw_pci_queue_elem_info` model SDQ/RDQ/CQ/EQ rings; `mlxsw_pci_aqs_init()` provisions all async queues; `mlxsw_pci_cmd_exec()` drives the command interface registers; `mlxsw_pci_skb_transmit()` posts packet WQEs; `mlxsw_pci_napi_poll_cq_rx()/tx()` service completions.
- Configuration/protocol: queue topology and sizes are validated against hardware-reported AQ capabilities; reset flow chooses between PCI reset and software reset based on `MCAM`; CQE version selection is resource-driven and affects parsing behavior; bus features advertise `MLXSW_BUS_F_TXRX | MLXSW_BUS_F_RESET`.
- Dependencies: PCI, DMA, NAPI, page_pool, skbuff, mlxsw command/core/resources/port/txheader layers, and binary layout helpers in `pci_hw.h`.
- Integration role: primary high-performance backend. It registers a `struct mlxsw_bus` named `"pci"`, provides packet transport and clock reads, negotiates config profile settings, maps firmware area pages, and reconnects cleanly across PCI reset callbacks.
- Risks: many moving parts depend on precise producer/consumer and owner-bit semantics; queue init/fini ordering is delicate. Error handling is extensive but still assumes firmware-reported queue shapes exactly match compiled constants. Reset/reprobe logic re-registers the core from PCI error handlers, so lifetime bugs here would be severe.
- Study notes: RX uses page_pool-backed multi-page SG assembly sized from MTU, while TX maps up to `MLXSW_PCI_WQE_SG_ENTRIES` fragments and linearizes if necessary. CQE v2 unlocks extra metadata such as timestamps, mirror reason, ACL cookie index, and sampled/mirrored TX-port information.

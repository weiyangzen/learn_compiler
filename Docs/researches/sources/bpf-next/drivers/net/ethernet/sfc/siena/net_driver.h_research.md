# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/net_driver.h

Source group: `group-002647-2daa79931935`
Grouped report: `Docs/researches/groups/group-002647-2daa79931935_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/net_driver.h`
- Purpose: central driver ABI/header defining core constants, queue/channel/NIC state structures, filter/RFS/PTP/XDP integration points, and the large `struct efx_nic_type` callback table.
- Important symbols/configuration: `struct efx_nic`, `struct efx_channel`, `struct efx_tx_queue`, `struct efx_rx_queue`, `struct efx_nic_type`, `struct efx_mtd_partition`, `enum efx_phy_mode`, `struct efx_link_state`, feature/queue-size constants, and helper macros like `efx_for_each_channel`.
- Dependencies: broad kernel networking surface (`netdevice`, ethtool, MDIO, MTD, XDP, PCI, workqueues, timers, busy-poll).
- Integration role: this is the schema other Siena files program against; almost every source file here reads or writes `efx_nic` state and dispatches through `efx->type`.
- Risks: many fields carry locking/cacheline placement contracts only documented in comments; callback misuse can break IRQ, DMA, filter, MTD, or timestamping paths; enum/bit definitions like `EFX_FC_*` and queue type flags are shared semantic glue across subsystems.
- Study notes: start with `struct efx_nic` and `struct efx_nic_type`; most other headers/files are specializations of those contracts.

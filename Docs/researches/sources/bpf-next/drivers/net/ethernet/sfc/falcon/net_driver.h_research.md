# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/net_driver.h

Source group: `group-002640-014b7d991b8f`
Grouped report: `Docs/researches/groups/group-002640-014b7d991b8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/net_driver.h`
Purpose: central driver-wide type and interface header for the Falcon-era `ef4` stack.

Important symbols/configuration: defines queue/channel/NIC limits, MTU and RX alignment constants, DMA buffer abstractions, TX/RX queue data structures, channel structures, PHY operations, filter interfaces, flow-control flags, and the very large `struct ef4_nic_type` vtable. It also provides many inline helpers/macros for queue/channel iteration, buffer lookup, feature calculation, and frame-length computation.

Dependencies/integration role: this is the architectural hub. It includes `enum.h`, `bitfield.h`, and `filter.h`, plus numerous kernel networking headers. Every subsystem in the subset depends on `struct ef4_nic`, `struct ef4_channel`, queue structs, or the `ef4_nic_type`/`ef4_phy_operations` callback contracts defined here.

Risks: this header is dense and highly coupled. Many fields are protected by different locks (`rtnl`, `mac_lock`, `biu_lock`, queue-local cacheline discipline), so misuse can create subtle races. The callback tables are broad, making partial NIC implementations easy to get wrong if any required method or invariant is omitted.

Study notes: treat `struct ef4_nic` plus `struct ef4_nic_type` as the core object model. The comments are unusually valuable: they describe ownership, fast-path cacheline partitioning, queue semantics, and lock expectations that are not enforced by types.

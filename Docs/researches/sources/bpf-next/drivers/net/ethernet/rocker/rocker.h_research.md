# Research: sources/bpf-next/drivers/net/ethernet/rocker/rocker.h

Source group: `group-002633-ae21202c2363`
Grouped report: `Docs/researches/groups/group-002633-ae21202c2363_research.md`

## `sources/bpf-next/drivers/net/ethernet/rocker/rocker.h`
- Purpose: internal driver interface for Rocker core and “world” backends.
- Important symbols/configuration: `struct rocker_desc_info` and `struct rocker_dma_ring_info` wrap DMA descriptor/ring state; `struct rocker_port` models each exposed netdev and its TX/RX NAPI rings; `struct rocker` is the device-global state including PCI mapping, MSI-X vectors, cmd/event rings, FIB notifier, workqueue, and backend private storage; `struct rocker_world_ops` is the plug-in API for backend behavior.
- Dependencies: includes `rocker_hw.h` for hardware ABI, plus Linux notifier, neighbour, switchdev, netdevice, and kernel types.
- Integration role: this is the main software architecture boundary. Core code can manage hardware/rings while backend implementations such as `rocker_ofdpa_ops` supply port semantics, FDB/VLAN operations, bridge integration, and FIB reactions.
- Risks: the `world_ops` surface is large and stateful, so backend/core contract mismatches can break bridge or routing offload behavior; multiple layers own private pointers (`wpriv`, `port->wpriv`), making lifetime discipline important.
- Study notes: read `struct rocker_world_ops` as the feature map of the driver: STP, bridge flags, ageing, VLAN/FDB, master linking, neighbour handling, MAC/VLAN learning events, and IPv4 FIB offload hooks.

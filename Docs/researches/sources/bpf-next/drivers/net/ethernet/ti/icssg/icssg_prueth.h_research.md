# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_prueth.h

Source group: `group-002668-e7aa8f12677e`
Grouped report: `Docs/researches/groups/group-002668-e7aa8f12677e_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_prueth.h`
- Purpose: top-level private header for runtime state, constants, queue limits, feature flags, DMA/NAPI channel structs, platform data, firmware-name tables, and exported helper prototypes.
- Important symbols: `struct prueth_emac` is the per-port state carrier; `struct prueth` is the device-global state; `PRUETH_MAX_TX_QUEUES`, `PRUETH_MAX_TX_TS_REQUESTS`, `ICSSG_MIN_COALESCE_USECS`, VLAN defaults, and `prueth_emac_slice()` are key shared definitions.
- Dependencies: pulls in networking, PRUSS, DMA, XDP/XSK, and local ABI headers `icssg_config.h`, `icss_iep.h`, `icssg_switch_map.h`.
- Integration role: shared contract across all ICSSG source files; almost every subsystem mutates fields here.
- Risks: `struct prueth_emac` mixes fast-path DMA, PHY/link, timestamping, VLAN multicast, and XDP/XSK state, so lifecycle ordering matters; prototype surface is wide, reflecting tight internal coupling; `vlan_mcast_list[MAX_VLAN_ID]` hard-bakes 256-entry VLAN assumptions into memory layout.
- Study notes: comments clearly separate host-visible ports from firmware/switch physical ports; the helper prototypes show subsystem boundaries even when implementations are elsewhere.

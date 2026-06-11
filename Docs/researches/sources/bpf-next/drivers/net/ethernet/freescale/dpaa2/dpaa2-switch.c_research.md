# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch.c

Source group: `group-002451-64da622d4a9e`
Grouped report: `Docs/researches/groups/group-002451-64da622d4a9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch.c`
- Purpose: full Linux netdev/switchdev driver for a DPAA2 `dpsw` object. It probes the MC object, creates one `net_device` per switch port, manages the CPU control interface, and translates bridge/VLAN/FDB/TC operations into MC firmware calls.
- Important symbols/configuration: `DPSW_MIN_VER_MAJOR/MINOR` gates supported firmware API; `DEFAULT_VLAN_ID` and pervasive VLAN-aware logic show the driver cannot operate VLAN-unaware; `dpaa2_switch_port_ops` exposes ndo hooks; `dpaa2_switch_probe()/remove()` and `dpaa2_switch_driver_init()/exit()` are the module lifecycle entry points.
- Dependencies: heavy use of the Management Complex APIs (`dpsw_*`, `fsl_mc_*`, `dpbp_*`), DPAA2 I/O portal helpers (`dpaa2_io_*`), switchdev/bridge notifier APIs, NAPI/workqueues, DMA/IOMMU mapping, and MAC endpoint helpers declared elsewhere (`dpaa2_mac_*`).
- Integration role: this file is the orchestration layer tying firmware objects to Linux networking. It owns port/FDB/filter-block allocation, per-port MAC attachment, RX/TX FD handling on the control interface, IRQ-driven link/endpoint changes, bridge join/leave flows, FDB offload notifications, and TC flower/matchall block binding through ACL tables.
- Risks/study notes: `dpaa2_switch_fdb_iterate()` drops callback errors and always returns `0` after `end:`; its `err_dump` path unmaps with `DMA_TO_DEVICE` after a `DMA_FROM_DEVICE` map; `dpaa2_switch_port_vlans_add()` repeats the same `dpsw_get_attributes()`/space check twice; `dpaa2_switch_prechangeupper_sanity_checks()` returns `0` after reporting the “VLAN uppers are present” error, which looks inconsistent with the other sanity failures; dynamic-FDB type checks use two differently named constants (`DPSW_FDB_ENTRY_DINAMIC` vs `DPSW_FDB_ENTRY_TYPE_DYNAMIC`), worth verifying against the visible ABI headers.

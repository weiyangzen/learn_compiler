# Research: sources/bpf-next/fs/smb/smbdirect/devices.c

Source group: `group-003672-8a1a65be5eea`
Grouped report: `Docs/researches/groups/group-003672-8a1a65be5eea_research.md`

## `sources/bpf-next/fs/smb/smbdirect/devices.c`
- Purpose: module-level RDMA device discovery and netdev-to-RDMA-capability classification.
- Important symbols/configuration: `smbdirect_ib_client_add/remove/rename`, `smbdirect_netdev_rdma_capable_node_type()`, `smbdirect_devices_init()/exit()`. Capability gating is centered on `smbdirect_frwr_is_supported()`.
- Dependencies: IB client registration, device/port protocol helpers, `net_device` relationships, global device list in `smbdirect_globals`.
- Integration role: tracks RDMA-capable devices so SMB layers can query whether a network device can support SMB Direct and what node type it maps to.
- Risks: device list is maintained under rwlock and stores raw `ib_device *`; correctness depends on IB client callbacks and lookup helpers remaining in sync with device lifetime. VLAN/bridge probing checks only lower devices one level down.
- Study notes: the node-type policy is intentionally narrow: only IB/ROCE (`RDMA_NODE_IB_CA`) and iWARP (`RDMA_NODE_RNIC`) with FRWR support are considered usable.

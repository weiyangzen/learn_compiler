# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_nve.c

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_nve.c`
- Purpose: core network virtualization encapsulation management for Spectrum, covering global tunnel lifecycle, per-FID enable/disable, multicast flood lists, IPv6 remote-address maps, ECN/QoS register initialization, and per-port NVE setup.
- Important symbols: tunnel refcounting via `mlxsw_sp_nve_tunnel_init/fini()`, multicast flood list structures `mlxsw_sp_nve_mc_list` / `mlxsw_sp_nve_mc_record`, FID APIs `mlxsw_sp_nve_flood_ip_add/del()`, `mlxsw_sp_nve_fid_enable/disable()`, and IPv6 address map APIs `mlxsw_sp_nve_ipv6_addr_map_replace/del()`.
- Hardware encoding: NVE flood destinations are stored as KVDL-backed chained `TNUMT` records, with separate IPv4 and IPv6 entry handlers. IPv6 entries allocate per-address KVDL pointers; FID state stores the first-record KVDL index.
- Dependencies: KVDL allocator, IPv6 address KVDL helpers, FID/VNI APIs, register writers (`TNQCR`, `TNEEM`, `TNDEM`, `SFDF`, `TNQDR`), and per-type ops arrays populated with VXLAN handlers.
- Integration role: shared NVE manager above protocol-specific implementations, ensuring all active FIDs share a compatible global tunnel config and that flood/offload metadata stays synchronized with hardware.
- Risks: first-record KVDL index is a stable FID property, so deleting the head record requires record swapping logic; refcounted single global tunnel config means conflicting FID tunnel settings are rejected. Cleanup on disable touches flood lists, FDB flush, IPv6 maps, and global tunnel state in a fixed order.
- Study notes: the multicast flood list code is the most intricate part; follow add/delete around `mlxsw_sp_nve_mc_record_refresh()` and `mlxsw_sp_nve_fid_flood_index_set/clear()`.

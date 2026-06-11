# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ipip.c

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ipip.c`
- Purpose: implements IP-in-IP/GRE tunnel parameter extraction and hardware offload plumbing for Spectrum overlay loopback, nexthop, decap, ECN handling, and tunnel-change updates.
- Important symbols: `mlxsw_sp_ipip_netdev_parms{4,6}()`, `mlxsw_sp_ipip_netdev_saddr()`, `mlxsw_sp_ipip_can_offload_gre{4,6}()`, `mlxsw_sp_ipip_decap_config_gre{4,6}()`, `mlxsw_sp_ipip_nexthop_update_gre{4,6}()`, and ops tables `mlxsw_sp1_ipip_ops_arr[]` / `mlxsw_sp2_ipip_ops_arr[]`.
- Configuration and constraints: only GRE over IPv4/IPv6 is represented here; supported tunnel features are narrow: key flag optionally allowed, TTL/TOS must inherit in the specific Linux representation expected, and local/remote addresses must both be set. Linux-valid LWT/NBMA-style incomplete tunnels are explicitly not offloaded.
- Dependencies: Linux tunnel structs (`ip_tunnel`, `ip6_tnl`), Spectrum register writers (`RATR`, `RTDP`, `TIEEM`, `TIDEM`), IPv6 KVDL address management, and higher-level tunnel-entry update helpers declared elsewhere.
- Integration role: fills the per-tunnel `mlxsw_sp_ipip_ops` contract used by router/tunnel management code to build decap entries, adjacency objects, and overlay loopback RIFs.
- Risks: IPv6 remote address changes require KVDL index replacement with manual rollback; GRE4 remote-address set/unset are no-ops, so IPv4 uses direct address storage while IPv6 relies on address indirection; change handling differentiates tunnel/decap/nexthop updates, so stale hardware is possible if callers violate the intended update flow.
- Study notes: compare the `gre4` and `gre6` ops tables carefully; Spectrum-1 sets `double_rif_entry` for GRE6 while Spectrum-2 does not.

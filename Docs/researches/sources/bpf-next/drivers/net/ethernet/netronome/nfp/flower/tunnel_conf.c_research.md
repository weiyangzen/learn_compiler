# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/tunnel_conf.c

Source group: `group-002604-320b5bdf2ffb`
Grouped report: `Docs/researches/groups/group-002604-320b5bdf2ffb_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/tunnel_conf.c`
- Purpose: manages tunnel endpoint offload state, route/neighbour synchronization, MAC index offload, pre-tunnel rule programming, and tunnel keepalive handling.
- Important symbols/config:
  - Limits/flags: `NFP_FL_MAX_ROUTES`, `NFP_TUN_PRE_TUN_RULE_LIMIT`, `NFP_TUN_PRE_TUN_*`, `NFP_TUN_MAC_OFFLOAD_DEL_FLAG`.
  - Endpoint lists: IPv4/IPv6 offload caches and bulk writers `nfp_tun_write_ipv4_list()` / `nfp_tun_write_ipv6_list()`.
  - Neighbour handling: notifier `nfp_tun_neigh_event_handler()`, worker `nfp_tun_neigh_update()`, payload writer `nfp_tun_write_neigh()`.
  - MAC index sharing: `nfp_tun_offloaded_mac`, `nfp_tunnel_add_shared_mac()`, `nfp_tunnel_del_shared_mac()`.
  - Pre-tunnel programming: `nfp_flower_xmit_pre_tun_flow()` / `_del_flow()`.
- Dependencies: neighbour tables (`arp_tbl`, `nd_tbl`), routing lookups, representor/offloadable netdev helpers, `neigh_table_params` from `metadata.c`, and Flower state from `main.h`.
- Integration role: firmware-facing control plane for encapsulation/decapsulation support. `match.c` and `offload.c` record tunnel endpoint usage; this file keeps firmware’s route/MAC/neighbour state coherent with Linux networking state.
- Risks:
  - `nfp_tunnel_request_route_v4()` and `_v6()` call `dev_put(netdev)` on the shared failure path even when `netdev` may never have been initialized after a failed lookup; that is a visible error-prone pattern.
  - `nfp_tun_write_neigh()` combines table mutation, flow linking, and firmware transmit under `predt_lock`; long or failing paths can amplify contention.
  - `nfp_tunnel_config_stop()` destroys `ipv6_off_lock` but not `ipv4_off_lock`, an asymmetry worth checking.
- Study notes: the pre-tunnel/neighbor linkage revolves around matching `loc_mac`/`rem_mac` and writing `host_ctx`/VLAN info into neighbor payload extensions.

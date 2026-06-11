## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.c`

**Purpose:**  
This chunk covers router-facing netdevice event handling, RIF lifecycle/configuration, IP-in-IP loopback RIF handling, multipath hash programming, DSCP priority mapping, and top-level router init/fini for Mellanox Spectrum.

**Important symbols and configuration:**

- `mlxsw_sp_router_netdevice_event()` is the central netdevice notifier handler. It serializes under `router->lock`, registers/unregisters CRIFs, and dispatches offload xstats, IPIP, router-port, and VRF events.
- `mlxsw_sp_crif_register()` / `mlxsw_sp_crif_unregister()` manage CRIF objects keyed by `net_device`, including cleanup of nexthops attached to a CRIF.
- VRF handling flows through `mlxsw_sp_netdevice_vrf_event()`, `mlxsw_sp_port_vrf_join()`, and `mlxsw_sp_port_vrf_leave()`, recreating RIFs when a device changes VRF.
- LAG router membership is handled by `mlxsw_sp_router_port_join_lag()` / `leave_lag()`, applying router joins to the default VID and VLAN uppers.
- RIF operation tables:
  - `mlxsw_sp_rif_subport_ops`
  - `mlxsw_sp_rif_fid_ops`
  - `mlxsw_sp1_rif_vlan_ops`
  - `mlxsw_sp2_rif_vlan_ops`
  - `mlxsw_sp1_rif_ipip_lb_ops`
  - `mlxsw_sp2_rif_ipip_lb_ops`
- ASIC generation selection is done via `mlxsw_sp1_rif_ops_arr` and `mlxsw_sp2_rif_ops_arr`, installed by `mlxsw_sp1_router_init()` / `mlxsw_sp2_router_init()`.
- `CONFIG_IP_ROUTE_MULTIPATH` gates hardware ECMP hash programming through `mlxsw_sp_mp_hash_init()`.

**Hardware/register dependencies:**

- RIF programming uses `MLXSW_REG(ritr)` via helpers such as:
  - `mlxsw_sp_rif_subport_op()`
  - `mlxsw_sp_rif_fid_op()`
  - `mlxsw_sp_rif_vlan_op()`
  - `mlxsw_sp_rif_ipip_lb_ul_rif_op()`
- Router global configuration uses `MLXSW_REG(rgcr)` in `__mlxsw_sp_router_init()` / `__mlxsw_sp_router_fini()`.
- IPIP tunnel global config uses `MLXSW_REG(tigcr)`.
- Multipath hash config writes `MLXSW_REG(recr2)`.
- DSCP-to-priority mapping writes `MLXSW_REG(rdpm)`.

**Integration role:**

- Bridges Linux networking events into Spectrum hardware state:
  - netdevice register/unregister
  - address/MTU changes
  - VRF enslave/deslave
  - nexthop/FIB/netevent notifiers
  - offload xstats commands
- Integrates with kernel subsystems including netdevice notifiers, inet/inet6 address notifiers, FIB notifiers, nexthop notifiers, switchdev FDB notifications, devlink resource accounting, rhashtable, gen_pool, IDR, and RCU netdevice traversal.
- RIF configuration ties together hardware router interfaces, FIDs, flooding toward router port, FDB entries, macvlan replay/flush, MAC profile allocation, and VR ownership/refcounting.

**Risks and edge cases:**

- Error unwinding is complex and order-sensitive. RIF configure paths carefully undo FID flood setup, FDB operations, macvlan replay, hardware RITR writes, and MAC profile allocation.
- `mlxsw_sp_router_replay_inetaddr_up()` intentionally proceeds only when `crif` exists and `crif->rif` is absent, then passes `crif->rif` to `mlxsw_sp_rif_should_config()`. The callee must tolerate `NULL`, or this is a fragile path worth checking in the full file.
- Netdevice unregister can be delivered more than once; code handles `NETREG_UNREGISTERED` specially and warns on unexpected CRIF state.
- Multipath hash changes may require parser-depth refcount adjustment. Register write failure rolls parsing depth back, which is important for shared parser resources.
- `mlxsw_sp_ul_rif_get()` combines VR lifetime, UL RIF allocation, and refcounting. Any mismatch with `mlxsw_sp_ul_rif_put()` can leak RIF indices or prematurely destroy shared loopback RIFs.
- Macvlan replay/flush depends on walking upper devices under RCU-style traversal; caller locking context matters.
- Top-level `mlxsw_sp_router_init()` has many staged resources and notifier registrations. Fini and init-error paths must remain symmetric.

**Study notes:**

- Start with `mlxsw_sp_router_init()` and `mlxsw_sp_router_fini()` to understand lifecycle ordering.
- Then follow `mlxsw_sp_router_netdevice_event()` for runtime event dispatch.
- RIF behavior is split by RIF type through `struct mlxsw_sp_rif_ops`; generation-specific differences are mainly VLAN EFID handling and IPIP loopback handling.
- Register writes are the main hardware boundary: `RITR` for RIFs, `RGCR` for router globals, `RECR2` for ECMP hashing, `RDPM` for DSCP priority, and `TIGCR` for IPIP.
- The visible code favors strict rollback chains and warning checks, typical of kernel driver resource management around hardware state.

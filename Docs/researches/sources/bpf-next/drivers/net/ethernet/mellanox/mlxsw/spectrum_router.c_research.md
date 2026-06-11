# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.c/chunk-a4b38e270b12-00001-of-00002_research.md` |
| 2 | 262144-320878 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.c/chunk-a4b38e270b12-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a4b38e270b12-00001-of-00002`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.c` (chunk 1/2)

**Purpose**
This chunk is the core of Spectrum router offload state management. It translates Linux routing, neighbour, nexthop, multicast, and netdevice events into mlxsw hardware programming for router interfaces (RIFs), virtual routers (VRs), LPM trees, adjacency tables, neighbour tables, and tunnel decap/encap behavior.

**Important symbols / configuration**
- `struct mlxsw_sp_rif`, `mlxsw_sp_rif_ops`, `mlxsw_sp_crif`: router-interface model. `crif` is the device-keyed control object; `rif` is the hardware-facing router interface and may reference FIDs, counters, VRs, and neighbours.
- `struct mlxsw_sp_vr`, `struct mlxsw_sp_fib`, `struct mlxsw_sp_fib_node`, `struct mlxsw_sp_fib_entry`: VR/FIB model. A VR owns IPv4/IPv6 FIBs plus multicast tables; FIB nodes are keyed by prefix and hold one effective entry.
- `struct mlxsw_sp_lpm_tree`: shared hardware LPM tree descriptor with prefix-usage bitmap and refcounting. `mlxsw_sp_lpm_tree_get()/put()` and `mlxsw_sp_vrs_lpm_tree_replace()` manage shared tree reuse and replacement.
- `enum mlxsw_sp_fib_entry_type`: route action model, including `REMOTE`, `LOCAL`, `TRAP`, `BLACKHOLE`, `UNREACHABLE`, `IPIP_DECAP`, `NVE_DECAP`.
- `struct mlxsw_sp_neigh_entry`: offloaded neighbour state, keyed by `struct neighbour *`, with optional flow counter and backreferences from nexthops.
- `struct mlxsw_sp_nexthop`, `struct mlxsw_sp_nexthop_group`, `struct mlxsw_sp_nexthop_group_info`: nexthop and ECMP/resilient-group model. Tracks adjacency allocation, offload state, hardware stats, per-VR users, and individual member/bucket state.
- IPIP/NVE tunnel support: `mlxsw_sp_ipip_entry_*()`, `mlxsw_sp_fib_entry_decap_*()`, `mlxsw_sp_router_nve_promote_decap()/demote_decap()` connect local “ip2me” routes to decapsulation hardware programming.
- Hardware register programming is centralized through `mlxsw_reg_*` helpers for `RITR`, `RALUE`, `RATR`, `RAUHT`, `RALTA`, `RALST`, `RALTB`, `RATRAD`, `RICNT`, etc.

**Dependencies visible in chunk**
- Linux networking core: `fib_info`, `fib6_info`, `fib_nh`, nexthop notifier APIs, neighbour/ARP/ND tables, netdevice notifier events, VRF/l3mdev helpers, bridge/VLAN/macvlan/LAG helpers, multicast routing notifier types.
- mlxsw subsystems: `spectrum_cnt`, `spectrum_dpipe`, `spectrum_ipip`, `spectrum_mr`, `spectrum_mr_tcam`, `spectrum_span`, `fid`, KVDL allocation, core workqueues, device resources (`MAX_VRS`, `MAX_RIFS`, `MAX_LPM_TREES`).
- Generic kernel infra: `rhashtable`, `xarray`, `idr`, `genalloc`, `refcount_t`, delayed work, notifier chains.

**Integration role**
- Receives asynchronous kernel notifications:
  - FIB updates -> creates/replaces/deletes hardware routes.
  - Neighbour updates -> populates/removes neighbour table and refreshes dependent nexthops.
  - Nexthop object updates -> maintains object-backed ECMP/resilient groups.
  - Netdevice and address events -> creates/destroys/migrates RIFs and tunnel loopbacks.
- Maintains consistency across software and hardware:
  - Shared LPM tree selection based on active prefix lengths.
  - Adjacency allocation and mass-update when nexthop-group layout changes.
  - Offload flags pushed back into kernel route/nexthop objects.
  - RIF/neighbour/nexthop synchronization when devices appear, disappear, change VRF, MAC, MTU, or upper/lower topology.

**Notable behaviors**
- VR table normalization via `mlxsw_sp_fix_tb_id()`: local/default tables are collapsed into main for this driver’s purposes.
- FIB node model permits one active entry per prefix; replace logic preserves local-over-main precedence (`mlxsw_sp_fib4_allow_replace()`, `mlxsw_sp_fib6_allow_replace()`).
- When nexthop offload cannot be maintained, routes fall back to trap/CPU rather than hard failure.
- IPv6 multipath is represented as multiple `fib6_info` siblings; code explicitly aggregates and updates them together.
- Resilient nexthop groups get periodic activity polling via `RATRAD` and per-bucket hw-flag refresh.
- Tunnel loopback RIFs are recreated rather than edited; code demotes decap routes first to avoid stale hardware references.

**Risks / tricky areas**
- Heavy rollback paths: many create/update functions allocate multiple resources and then unwind across hardware, refcounts, lists, and hash tables. These are easy regression points.
- Concurrency is subtle: workqueue-delayed handling, notifier callbacks, RCU reads, RTNL use, and `router->lock` all interact. Functions like neighbour/FIB event workers depend on strict ordering.
- Hardware/software divergence risk: several update paths optimistically modify in-memory state before register writes and must restore on failure.
- Shared resource coupling:
  - LPM trees are shared across VRs by protocol and prefix-set.
  - Nexthop counters may be shared by object-backed members via `xarray`.
  - MAC profiles are shared and replaced conditionally.
- Tunnel handling has hidden policy limits: same-source-address tunnels in same underlay table are demoted because special HW treatment is “not implemented”.
- Some cleanup assumes previous state validity and uses `WARN_ON`; bad sequencing could leak offload flags, adjacency entries, or profile refs.

**Study notes**
- Read this chunk as layered subsystems:
  1. RIF counters and LPM/VR/FIB scaffolding.
  2. IPIP/NVE tunnel entry management.
  3. Neighbour table offload and polling.
  4. Nexthop / ECMP / resilient group orchestration.
  5. IPv4/IPv6 FIB entry creation and replacement.
  6. Multicast routing and netdevice/address-triggered RIF lifecycle.
- The main hardware write points are:
  - routes: `mlxsw_sp_fib_entry_op*()` -> `RALUE`
  - adjacency/nexthops: `mlxsw_sp_nexthop_*update()` -> `RATR`
  - neighbours: `mlxsw_sp_router_neigh_entry_op4/6()` -> `RAUHT`
  - RIF changes: `mlxsw_sp_rif_*()` / `mlxsw_sp_rif_edit()` -> `RITR`
- Useful anchors for later chunk reading:
  - `mlxsw_sp_rif_create()/destroy()`
  - `mlxsw_sp_nexthop_group_refresh()`
  - `mlxsw_sp_router_fib4_replace()` / `mlxsw_sp_router_fib6_replace()`
  - `mlxsw_sp_router_fib_event()`
- This chunk ends mid-function at `mlxsw_sp_router_netdevice_interesting()`, so later netdevice notifier dispatch and some remaining router init/fini logic are not visible here.

### Chunk 2: `chunk-a4b38e270b12-00002-of-00002`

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

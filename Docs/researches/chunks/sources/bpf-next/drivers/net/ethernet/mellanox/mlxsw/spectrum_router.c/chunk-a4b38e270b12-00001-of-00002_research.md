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

# Chunk Research: chunk_1dbc6a94a145_0001

Source path: `sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.c`  
Line range: 1-9757

## Scope

This chunk covers the first 9,757 lines of the Mellanox Spectrum router implementation. It defines most core router state and control paths for RIFs, virtual routers, LPM trees, IP-in-IP tunnel offload, neighbour tracking, nexthop groups, FIB programming, multicast routing hooks, inet address events, and the beginning of netdevice event filtering. The chunk ends inside `mlxsw_sp_router_netdevice_interesting()`, so the netdevice notifier dispatch and router/RIF operation tables continue in later chunks.

## APIs and Entry Points

- Exported or cross-file-visible helpers in this range include `mlxsw_sp_rif_counter_value_get()`, `mlxsw_sp_rif_counter_alloc()`, `mlxsw_sp_rif_counter_free()`, `mlxsw_sp_ipip_dev_ul_tb_id()`, `__mlxsw_sp_ipip_entry_update_tunnel()`, `mlxsw_sp_ipip_entry_demote_tunnel()`, `mlxsw_sp_ipip_demote_tunnel_by_saddr()`, `mlxsw_sp_router_nve_promote_decap()`, `mlxsw_sp_router_nve_demote_decap()`, neighbour accessors such as `mlxsw_sp_rif_neigh_next()`, `mlxsw_sp_neigh_entry_type()`, `mlxsw_sp_neigh_entry_ha()`, `mlxsw_sp_neigh4_entry_dip()`, `mlxsw_sp_neigh6_entry_dip()`, `mlxsw_sp_neigh_counter_get()`, `mlxsw_sp_neigh_ipv6_ignore()`, `mlxsw_sp_neigh_entry_counter_update()`, nexthop accessors such as `mlxsw_sp_nexthop_counter_enable()`, `mlxsw_sp_nexthop_counter_disable()`, `mlxsw_sp_nexthop_counter_get()`, `mlxsw_sp_nexthop_next()`, `mlxsw_sp_nexthop_is_forward()`, `mlxsw_sp_nexthop_ha()`, `mlxsw_sp_nexthop_indexes()`, `mlxsw_sp_nexthop_rif()`, `mlxsw_sp_nexthop_group_has_ipip()`, RIF helpers such as `mlxsw_sp_rif_by_index()`, `mlxsw_sp_rif_index()`, `mlxsw_sp_ipip_lb_rif_index()`, `mlxsw_sp_ipip_lb_ul_rif_id()`, `mlxsw_sp_rif_dev_ifindex()`, `mlxsw_sp_rif_has_dev()`, `mlxsw_sp_rif_dev_is()`, `mlxsw_sp_rif_destroy_by_dev()`, `mlxsw_sp_router_bridge_vlan_add()`, `mlxsw_sp_rif_subport_port()`, `mlxsw_sp_port_vlan_router_leave()`, and `mlxsw_sp_rif_macvlan_del()`.
- Static notifier callbacks and work handlers are central entry points inside the file: `mlxsw_sp_router_netevent_event()`, `mlxsw_sp_nexthop_obj_event()`, `mlxsw_sp_router_fib_event()`, `mlxsw_sp_inetaddr_event()`, `mlxsw_sp_inetaddr_valid_event()`, `mlxsw_sp_inet6addr_event()`, and `mlxsw_sp_inet6addr_valid_event()`.
- Hardware programming is mediated through MLXSW register payload helpers: RIF table `RITR`, RIF counters `RICNT`, LPM allocation/binding `RALTA`/`RALST`/`RALTB`, neighbour table `RAUHT`/`RAUHTD`, adjacency table `RATR`/`RATRAD`, adjacency mass update `RALEU`, and route entries `RALUE`.

## Core Data Model

- `struct mlxsw_sp_crif` represents a router-facing netdevice handle keyed by `struct net_device *`, stored in `router->crif_ht`, and owns a `nexthop_list` plus an optional `rif`. CRIF lifetime is intentionally decoupled from RIF lifetime so nexthops can refer to a device even before or after a RIF exists.
- `struct mlxsw_sp_rif` is the common router interface object: CRIF link, netdevice tracker, neighbour list, FID, MAC, MTU, RIF index and entry count, VR id, operations table, owning `mlxsw_sp`, and ingress/egress counter state. Subtypes include subport RIFs and IPIP loopback RIFs.
- `struct mlxsw_sp_vr` maps a kernel table id to a hardware VR id and contains IPv4/IPv6 FIBs, multicast routing tables, RIF count, and underlay RIF state.
- `struct mlxsw_sp_lpm_tree` tracks hardware LPM tree id, protocol, prefix usage bitmap, and per-prefix reference counts. `router->lpm.proto_trees[]` holds the default currently shared tree per protocol.
- FIB state is split into hashable `mlxsw_sp_fib_node` objects and protocol-specific entries: `mlxsw_sp_fib4_entry` stores `fib_info`, table id, DSCP, and route type; `mlxsw_sp_fib6_entry` stores a list of held `fib6_info` routes for IPv6 multipath.
- Nexthop state is grouped through `mlxsw_sp_nexthop_group` and flexible `mlxsw_sp_nexthop_group_info`. A group can be IPv4 `fib_info`, IPv6 route-list derived, or kernel nexthop object derived. Individual `mlxsw_sp_nexthop` entries track gateway address, ifindex, normalized weight, adjacency entry count, CRIF, neighbour or IPIP entry, offload flags, action, and optional counter.
- Neighbour state is keyed by kernel `struct neighbour *`, stored in `router->neigh_ht`, linked to a RIF and to nexthops that consume it, and can carry a flow counter.

## Control Flow

- Initialization/lifetime within this chunk follows a layered resource model: LPM trees are initialized from device resources, VR slots are allocated from `MAX_VRS`, FIBs bind to LPM trees, RIFs bind to VRs and FIDs, nexthop groups allocate KVDL adjacency space, and FIB entries program RALUE records.
- `mlxsw_sp_lpm_init()` reserves tree id 0 and creates empty IPv4/IPv6 proto trees. Prefix additions in `mlxsw_sp_fib_lpm_tree_link()` may create a new tree with the requested prefix bitmap and replace the tree for every VR currently using the old proto tree.
- VR creation (`mlxsw_sp_vr_create()`) builds IPv4 and IPv6 FIBs and multicast routing tables, then assigns table id. `mlxsw_sp_vr_put()` destroys an unused VR only when no RIFs, unicast FIB nodes, or multicast entries remain.
- IPIP offload tracks overlay devices in `router->ipip_list`. Overlay registration creates an IPIP loopback RIF and records tunnel params if the type-specific ops allow offload. Up/down/change/VRF/MTU events promote or demote decap FIB entries and refresh nexthops. Duplicate tunnel local addresses in the same underlay table are handled by demoting one tunnel because the hardware case is not implemented.
- NVE decap promotion stores a single `router->nve_decap_config`, finds an existing local trap FIB entry, and converts it to `MLXSW_SP_FIB_ENTRY_TYPE_NVE_DECAP`; demotion reverses that route back to trap.
- Neighbour events are queued from netevent context to workqueue context. The worker snapshots MAC and state under neighbour lock, then under router lock creates or updates `mlxsw_sp_neigh_entry`, programs or deletes RAUHT entries, updates `NTF_OFFLOADED`, refreshes dependent nexthop groups, and destroys unused disconnected neighbour entries.
- Periodic neighbour maintenance reads hardware activity dumps through RAUHTD and calls `neigh_event_send()` to keep kernel neighbour state active. Another delayed work probes unresolved nexthops to avoid an offload deadlock where hardware forwarding prevents kernel traffic from resolving the neighbour.
- Nexthop group refresh is the main adjacency state machine. It detects offload changes, allocates/reallocates KVDL adjacency ranges when needed, normalizes weights, writes RATR entries, refreshes kernel offload flags, mass-updates FIB entries with RALEU when an existing adjacency index changes, and falls back to route traps when allocation or programming fails.
- Kernel nexthop object events validate unsupported cases, build or replace `MLXSW_SP_NEXTHOP_GROUP_TYPE_OBJ` groups, handle resilient bucket replacement with optional active-bucket compare-after-write, report per-nexthop hardware statistics, and periodically reports resilient bucket activity to the nexthop core.
- FIB notifier events are copied into work items under RCU/atomic constraints and processed under `router->lock`. IPv4 replace/delete uses `fib_info` refs; IPv6 replace/append/delete holds all sibling `fib6_info` refs; multicast route/VIF events hold cache or netdev refs and run under RTNL plus router lock.
- FIB entry programming chooses RALUE action by `mlxsw_sp_fib_entry_type`: remote routes point at an adjacency index or trap index, local routes point at RIF, trap routes trap to CPU, blackhole/unreachable use local/discard or trap actions, and decap routes program tunnel actions. Hardware flags are refreshed after successful RALUE operations.
- RIF creation (`mlxsw_sp_rif_create()`) obtains a VR, allocates aligned RIF index entries, binds a CRIF, optionally obtains a FID, calls type-specific configure ops, registers the RIF with multicast routing tables, syncs neighbours and nexthops that were waiting for the RIF, enables L3 stats or dpipe counters, and increments RIF occupancy. Destroy reverses that sequence, pushes final L3 stats if needed, and frees CRIFs marked destroyable.
- Inet address events map netdevice topology into RIF create/destroy or subport join/leave: physical ports use default VID, VLAN devices use their VID, LAGs fan out to member ports, bridge masters can create 802.1Q/802.1D style RIFs, and macvlan events add/delete virtual MACs and VRRP IDs on the lower RIF.
- Port/RIF change handling edits MAC profile, RIF register MAC/MTU, FDB state, and multicast RIF MTU. Pre-change address validation rejects a MAC change when a shared profile would require a new MAC profile but the profile table is full.

## State and Synchronization

- `mlxsw_sp->router->lock` serializes most mutable router state: VR/FIB/RIF tables, CRIF and neighbour/nexthop relationships, IPIP list, hardware route programming, and RIF event handling.
- RTNL is acquired in contexts that interact deeply with netdevice state from deferred work, notably IPv6 address work and multicast FIB work. RCU is used for topology reads such as underlay device lookup, VLAN lookup, and lower-port detection.
- Kernel object references are carefully held across asynchronous work: `fib_info_hold()/put()`, `fib6_info_hold()/release()`, `mr_cache_hold()/put()`, `netdev_hold()/put()`, `neigh_clone()/release()`, and `neigh_hold()/release()` in neighbour entries.
- Reference counters guard shared LPM trees, subport RIFs, nexthop counters, nexthop-group VR links, MAC profiles, and the global adjacency trap entry (`router->num_groups`).
- Occupancy accounting uses atomics for `rifs_count`, `rif_mac_profiles_count`, and neighbour update count. ID and index allocation use `gen_pool` for RIF indexes, `idr` for MAC profiles, and `xarray` for shared nexthop object counters.

## Dependencies

- Linux networking core APIs: netdevice notifiers, inet/inet6 address notifiers, fib notifiers, fib rules, nexthop object notifier APIs, multicast route notifiers, neighbour tables, l3mdev/VRF helpers, bridge/VLAN/LAG helpers, macvlan internals, and offload xstats.
- mlxsw core/router dependencies from sibling headers include `spectrum.h`, `core.h`, `reg.h`, `spectrum_cnt.h`, `spectrum_dpipe.h`, `spectrum_ipip.h`, `spectrum_mr.h`, `spectrum_mr_tcam.h`, `spectrum_router.h`, and `spectrum_span.h`.
- Type-specific behavior is delegated to arrays not fully defined in this chunk: `router->ipip_ops_arr[]` for tunnel parsing/config/update/deconfig, `router->rif_ops_arr[]` for RIF setup/configure/deconfigure/FID/FDB callbacks, and device-specific router ops initialized later.
- Hardware resource values are read from `MLXSW_CORE_RES_*` for VR, RIF, LPM tree, and profile limits. KVDL adjacency allocation and counters are delegated to mlxsw core helpers.

## Risks and Invariants

- Error unwinding is dense and order-sensitive. Many creation paths partially program hardware before later steps fail, so regressions can leak KVDL entries, FIB flags, MAC profiles, counters, RIF indexes, neighbour refs, or fib refs.
- LPM tree replacement spans every VR using the old tree. The rollback loop in `mlxsw_sp_vrs_lpm_tree_replace()` is a critical invariant because partial RALTB rebinding would desynchronize software and hardware route lookup.
- RIF migration for IPIP loopback and bridge PVID changes uses a mock CRIF to prevent nexthops and tunnels from being unoffloaded while destroying the old RIF. Changes here can create stale adjacency entries referencing freed RIFs.
- FIB replacement intentionally refuses to let main-table routes replace local-table routes. This preserves local delivery/trap semantics and is easy to break when altering replacement logic.
- IPIP local-address conflict handling intentionally demotes conflicting tunnels rather than programming unsupported hardware state. Later code should not assume all eligible tunnels remain offloaded.
- Nexthop refresh falls back to traps on allocation/programming failures, and hardware offload flags must match this fallback. Any new failure path must update both `offloaded/should_offload` state and kernel flags.
- IPv6 multipath stores several `fib6_info` objects in one FIB entry. Append/delete paths update the nexthop group rather than recreating the whole route unless all nexthops are removed.
- Neighbour handling relies on future notifications if state changes after lock release. Missed reference or state updates can leave stale MACs programmed in RAUHT or nexthops stuck trapped.
- Offload xstats notification is deferred because collecting notification payload re-enters notifier paths and would deadlock on `router->lock`.
- The chunk ends inside a function body, so any analysis of netdevice registration/unregistration, router port events, VRF join/leave replay, and final init/fini must be completed from later chunks.

## Unresolved Cross-Chunk References

- `mlxsw_sp_router_netdevice_interesting()` is truncated at line 9757. Its return expression and all call sites in the netdevice notifier path continue in the next chunk.
- CRIF registration/unregistration, netdevice notifier dispatch, offload xstats command handling, router port/VRF join-leave replay, lag enslave/deslave replay, and RIF ops tables are referenced by this chunk but defined after this line range.
- Type-specific RIF operation implementations for subport, FID, VLAN, IPIP loopback, underlay RIFs, RIF table init/fini, IPIP init/fini, multipath hash init/fini, DSCP init, router init/fini, and exported router ops continue later.
- Several helpers are called but defined outside this file or later in this file: `mlxsw_sp_rif_fdb_op()`, `mlxsw_sp_port_*` helpers, `mlxsw_sp_fid_*` helpers, multicast router functions, IPIP ops implementations, parsing-depth helpers, KVDL and counter allocators, span respin, and global router initialization.
- Final notifier registration order, teardown order, and cleanup guarantees cannot be proven from this chunk alone because `mlxsw_sp_router_init()` and `mlxsw_sp_router_fini()` are outside the requested range.

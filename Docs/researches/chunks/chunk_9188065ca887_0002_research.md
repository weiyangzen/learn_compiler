# Chunk Research: chunk_9188065ca887_0002

Source path: `sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.c`
Line range: 9758-11784

## Scope

This chunk is the final slice of `spectrum_router.c`. It starts inside `mlxsw_sp_router_netdevice_interesting()` and then covers router-facing netdevice notifier handling, LAG replay helpers, RIF operation implementations for subport/FID/VLAN/IPIP loopback types, underlay RIF allocation, RIF table initialization, IPIP initialization, multipath hash hardware programming, DSCP priority programming, router global enable/disable, fallback loopback RIF setup, Spectrum-1/Spectrum-2 router operation selection, and the top-level `mlxsw_sp_router_init()` / `mlxsw_sp_router_fini()` lifecycle.

The chunk contains several externally visible symbols within this translation unit: `mlxsw_sp_netdevice_enslavement_replay()`, `mlxsw_sp_netdevice_deslavement_replay()`, `mlxsw_sp_router_port_join_lag()`, `mlxsw_sp_router_port_leave_lag()`, `mlxsw_sp_router_port()`, `mlxsw_sp_router_ul_rif_get()`, `mlxsw_sp_router_ul_rif_put()`, `mlxsw_sp1_router_ops`, `mlxsw_sp2_router_ops`, `mlxsw_sp_router_init()`, and `mlxsw_sp_router_fini()`.

## APIs And Data Defined

- CRIF registration APIs in lines 9762-9837 allocate, insert, remove, and free `struct mlxsw_sp_crif` entries for netdevices that the router tracks. Unregister removes the CRIF from the rhashtable, finalizes all nexthop types hanging off `crif->nexthop_list`, and either marks the CRIF destroyable when a RIF still references it or frees it immediately.
- Netdevice notifier dispatch in lines 9839-10004 classifies offload xstats events, router port MTU/MAC events, and VRF upper-device events. It routes L3 offload statistics commands to RIF stats helpers, routes `NETDEV_CHANGEMTU` / `NETDEV_CHANGEADDR` / `NETDEV_PRE_CHANGEADDR` to router port handlers, and recreates or destroys a RIF when an L3 device joins or leaves a VRF.
- Enslavement/deslavement replay helpers in lines 10006-10114 replay `NETDEV_UP` address processing over an upper device and its uppers, rolling back successfully replayed devices on error. The context tracks `done`, `extack`, and whether replay is happening during deslavement.
- LAG router join/leave APIs in lines 10116-10231 route a physical port VLAN into an existing LAG router setup. Join first handles default VID, then each VLAN upper of the LAG, and unwinds only the VLANs already joined if a later join fails. Public join/leave wrappers serialize through `router->lock`.
- `mlxsw_sp_router_netdevice_event()` in lines 10233-10276 is the netdevice notifier callback registered later by router init. It acquires `router->lock`, handles CRIF creation on `NETDEV_REGISTER`, delegates IPIP overlay/underlay, router, VRF, and xstats events, handles CRIF teardown on `NETDEV_UNREGISTER`, and returns `notifier_from_errno(err)`.
- Macvlan replay/flush helpers in lines 10278-10336 add router FDB entries for upper macvlan devices during RIF configuration and remove those entries during cleanup. These helpers walk all upper devices under the netdevice hierarchy and filter on `netif_is_macvlan()`.
- RIF operation tables are defined for subport, FID, VLAN, and IPIP loopback RIFs. `mlxsw_sp_rif_subport_ops`, `mlxsw_sp_rif_fid_ops`, `mlxsw_sp1_rif_vlan_ops`, `mlxsw_sp2_rif_vlan_ops`, `mlxsw_sp1_rif_ipip_lb_ops`, and `mlxsw_sp2_rif_ipip_lb_ops` populate the `struct mlxsw_sp_rif_ops` hooks consumed by earlier generic RIF creation code.
- Spectrum-1 and Spectrum-2 RIF ops arrays in lines 10818-10823 and 11019-11024 select the generation-specific VLAN and IPIP loopback operations while sharing subport and FID operations.
- Underlay RIF management in lines 10825-10969 creates generic loopback RIFs for IPIP underlay use, stores them in `router->rifs`, tracks `router->rifs_count`, references the owning VR, and exposes locked get/put wrappers for other mlxsw modules.
- RIF resource initialization in lines 11026-11113 allocates the router RIF pointer array, creates a `gen_pool` for RIF index allocation, initializes the MAC profile `idr`, initializes occupancy counters, and registers devlink resource occupancy callbacks.
- IPIP initialization in lines 11115-11155 programs the TIGCR register and initializes ECN encapsulation/decapsulation state. Spectrum-1 and Spectrum-2 initialization functions select different IPIP operation arrays before using the common IPIP init path.
- Multipath hash support in lines 11170-11460 is conditional on `CONFIG_IP_ROUTE_MULTIPATH`. It builds a `mlxsw_sp_mp_hash_config` from IPv4 and IPv6 sysctls, packs RECR2 header/field enable bits, optionally raises parsing depth for inner IPv6/custom inner fields, writes the hardware RECR2 register, and has a no-op fallback when multipath support is not built.
- Router lifecycle APIs in lines 11462-11784 program DSCP priority mapping, enable/disable router global configuration through RGCR, create a fallback loopback CRIF/RIF for blackhole nexthops, select Spectrum-1/Spectrum-2 router ops, perform staged initialization, register all notifiers, and tear everything down in the reverse order.

## Control Flow

The primary event path is netdevice notification. `mlxsw_sp_router_netdevice_event()` serializes every netdevice event under `router->lock`. Registration first attempts CRIF creation for interesting devices; unregister always runs after event-specific handling so CRIF removal can clean up nexthops tied to the device. Between those endpoints, the dispatcher prioritizes L3 offload xstats, then IPIP overlay and underlay handlers, then ordinary router port MTU/MAC change handlers, then VRF upper-device changes.

The RIF configuration paths follow a common enable-and-unwind pattern. Subport, FID, and VLAN configure functions acquire a MAC profile, program a RITR entry, enable flood delivery to the router port where applicable, replay macvlan addresses, add the RIF MAC to the FDB, and bind the FID to the RIF. Every error label undoes only the steps that already succeeded, in reverse order. Deconfigure paths mirror this sequence by unbinding the FID, deleting FDB entries, flushing macvlan entries, disabling flooding, disabling the RITR entry, and dropping the MAC profile.

IPIP loopback control flow differs by ASIC generation. Spectrum-1 loopback RIF configuration obtains the underlay VR by table ID and programs the IPIP loopback operation with the underlay VR ID and a zero underlay RIF. Spectrum-2 obtains a separately allocated generic underlay RIF, then programs the IPIP loopback operation with that RIF index. The corresponding deconfigure paths decrement either the VR RIF count or the underlay RIF reference count.

Router initialization is a long staged constructor. It allocates `struct mlxsw_sp_router`, assigns ASIC-specific operation tables, initializes list/work state, enables global router hardware, initializes IPIP, CRIF/RIF/nexthop hash tables and resources, initializes LPM/multicast routing/VRs/loopback RIF/neighbour handling, programs multipath hash and DSCP state, and finally registers address, validator, netevent, netdevice, nexthop, and FIB notifiers. Each `goto` label unwinds one completed stage. `mlxsw_sp_router_fini()` assumes full successful initialization and performs the inverse sequence directly.

## State And Data Effects

- `router->crif_ht` maps interesting netdevices to CRIFs. CRIFs carry `nexthop_list`, `rif`, and `can_destroy` state that coordinates netdevice lifetime with RIF lifetime.
- `router->lock` is the visible serialization primitive for netdevice notifications, public LAG join/leave, and public underlay RIF get/put wrappers. Many helpers in this chunk assume the caller already holds this lock.
- RIF state is stored in `router->rifs[rif_index]`, `router->rifs_table`, `router->rifs_count`, `router->rif_mac_profiles_idr`, and `router->rif_mac_profiles_count`. Init/fini warns if RIFs or MAC profiles remain at teardown.
- FID/RIF configuration mutates hardware and software state: RITR router interface entries, FID flood lists for multicast and broadcast, FID-to-RIF binding, FDB entries for the RIF MAC and macvlan MACs, and RIF MAC profile references.
- Underlay RIF state is shared through `vr->ul_rif`, `vr->ul_rif_refcnt`, and `vr->rif_count`. `mlxsw_sp_ul_rif_get()` increments an existing refcount when possible or creates a new RIF and sets the refcount to one.
- Multipath hash state is reflected in `router->inc_parsing_depth` and in hardware RECR2 configuration. If inner hashing requires deeper parsing, parsing depth is incremented before the register write and restored on write failure or finalization.
- Hardware registers touched in this range include RITR for multiple RIF types, TIGCR for IPIP tunnel global config, RECR2 for ECMP hash fields, RDPM for DSCP-to-priority mapping, and RGCR for global router configuration.
- Notifier registration state is stored in `router->inetaddr_nb`, `router->inet6addr_nb`, validator notifier blocks, `router->netevent_nb`, `router->netdevice_nb`, `router->nexthop_nb`, and `router->fib_nb`.

## Dependencies

- Linux networking APIs: netdevice notifier events, VRF/L3 master checks, LAG and bridge master checks, VLAN helpers, `netdev_walk_all_upper_dev_rcu()`, `netdev_for_each_upper_dev_rcu()`, `netif_is_macvlan()`, `netif_is_macvlan_port()`, bridge FDB lookup, switchdev FDB notifications, FIB/nexthop/netevent/address notifier registration, RT tables, and IPv4/IPv6 multipath hash sysctls.
- mlxsw router internals outside this chunk: CRIF allocation/lookup/insert/remove/free, generic RIF allocation/free/index management, RIF MAC profile management, RIF FDB operations, RIF address event handling, RIF lookup by device/index, `mlxsw_sp_rif_should_config()`, router port change/pre-change handlers, IPIP overlay/underlay event handlers, IPIP ECN init, IPIP loopback operations, nexthop type finalization, LPM/multicast/VR/neighbour initialization, and FIB flush/event handlers.
- mlxsw hardware register helpers: `mlxsw_reg_ritr_*`, `mlxsw_reg_tigcr_pack()`, `mlxsw_reg_recr2_*`, `mlxsw_reg_rdpm_pack()`, `mlxsw_reg_rgcr_*`, and `mlxsw_reg_write()`.
- mlxsw core/resource/devlink dependencies: `MLXSW_CORE_RES_VALID()`, `MLXSW_CORE_RES_GET()`, `mlxsw_core_max_ports()`, `mlxsw_core_flush_owq()`, devlink resource occupancy registration, `priv_to_devlink()`, and the ordered workqueue used by router notifications.
- Kernel allocator and container infrastructure: `kzalloc_obj()`, `kzalloc_objs()`, `rhashtable_init()/destroy()`, `gen_pool_create()/add()/destroy()`, `idr_init()/destroy()`, atomics, refcounts, mutexes, lists, delayed work, bitmaps, and `jhash()`.
- ASIC-specific globals defined elsewhere or earlier in the file: `mlxsw_sp1_adj_grp_size_ranges`, `mlxsw_sp2_adj_grp_size_ranges`, `mlxsw_sp1_ipip_ops_arr`, `mlxsw_sp2_ipip_ops_arr`, and the RIF/IPIP type enums declared outside this chunk.

## Risks And Invariants

- The notifier dispatch order is semantically important. IPIP devices are intercepted before generic router/VRF processing, and unregister cleanup runs after event handling. Reordering can leave stale CRIF/RIF/nexthop state or send an event to the wrong subsystem.
- CRIF unregister has a deferred-free invariant: if `crif->rif` is still present, only `can_destroy` is set. RIF teardown must later observe this and free the CRIF; otherwise netdevice unregister can leak CRIF memory or leave stale nexthop references.
- `mlxsw_sp_router_replay_inetaddr_up()` skips when `!crif || crif->rif`, then calls `mlxsw_sp_rif_should_config(crif->rif, ...)`. Within this chunk that appears to pass NULL to a RIF predicate after requiring `crif->rif` to be absent. This may depend on behavior visible in earlier chunks or may be a real inverted-condition risk; it should be reconciled with the definition of `mlxsw_sp_rif_should_config()` and the surrounding address replay logic.
- RIF configure error unwinds must remain exact. Missing one unwind step can leak MAC profile refs, leave router-port flooding enabled, leave macvlan or RIF MAC FDB entries installed, or leave FID-to-RIF bindings inconsistent with hardware RITR state.
- Underlay RIF get/put assumes balanced callers and valid indices. Public put warns on a missing `router->rifs[ul_rif_index]`, but double puts or stale indices can still corrupt the VR/RIF reference model if callers outside this chunk break the contract.
- Multipath hash parsing-depth adjustment has a two-phase invariant: parsing depth is changed before RECR2 is written and must be rolled back if the register write fails. Future changes that add new error exits after depth adjustment must preserve rollback.
- `mlxsw_sp_ipips_init()` returns immediately if ECN decap init fails after ECN encap init succeeds; this chunk does not show a matching partial cleanup path. That may be safe if the ECN init helpers are idempotent/static, but it is an unresolved lifecycle risk from this view.
- Router init and fini orders are coupled. Any new stage added to `mlxsw_sp_router_init()` needs a matching error label and a matching full-fini action in the right relative position, especially before notifier registration where asynchronous callbacks become possible.
- Several fini paths ignore register write errors by design, including RGCR disable and RIF/IPIP loopback disable calls. This is common for teardown, but it means failed hardware cleanup can only be detected by later warnings or device reset behavior.

## Unresolved Cross-Chunk References

- The chunk starts inside `mlxsw_sp_router_netdevice_interesting()`. Lines 9741-9757 define the function header and the first checks for LAG, bridge, mlxsw port, IPIP overlay, L3 master, and VLAN detection; this chunk only contains the final return expression for VLAN real-device checks.
- The definitions of `struct mlxsw_sp_rif_ops`, `struct mlxsw_sp_router_ops`, `struct mlxsw_sp_router`, `struct mlxsw_sp_crif`, and the RIF/IPIP enums are earlier in the file or in headers. This chunk shows operation table instances but not the full contract for every hook.
- The generic RIF creation/destruction path that consumes the `struct mlxsw_sp_rif_ops` tables is outside this chunk. That code determines when `.setup`, `.configure`, `.deconfigure`, `.fid_get`, and `.fdb_del` are called and what locks are held.
- Address-event logic is mostly outside this chunk. `__mlxsw_sp_inetaddr_event()`, `mlxsw_sp_inetaddr_event()`, `mlxsw_sp_inet6addr_event()`, validator callbacks, and `mlxsw_sp_rif_should_config()` need to be read with lines 10013-10114 to confirm the replay behavior and the possible NULL-RIF condition.
- IPIP overlay/underlay event handlers and `mlxsw_sp_rif_ipip_lb_op()` are outside this range. This chunk shows how IPIP RIF ops are selected and called, but not how tunnel devices map to loopback configuration or how underlay table IDs are computed.
- `mlxsw_sp_nh_grp_activity_work`, nexthop hash-table parameters, nexthop notifier handling, LPM, multicast routing, VR, neighbour, and FIB event internals are outside this chunk. Router init wires them together, but their behavior and teardown invariants require earlier chunks.
- There are no lines after 11784 in this file. This chunk includes the file tail, so all forward references are to symbols defined in earlier chunks or other source/header files rather than to later code in this file.

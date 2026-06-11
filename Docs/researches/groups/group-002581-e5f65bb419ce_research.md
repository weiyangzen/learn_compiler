## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_buffers.c`
- Purpose: shared-buffer and headroom management for Spectrum ports. It programs HW buffer registers (`SBPR`, `SBCM`, `SBPM`, `SBMM`, `PBMC`, `PPTB`, `SBIB`, `SBSR`) and exposes devlink shared-buffer control/occupancy hooks.
- Important state:
  - `mlxsw_sp_sb` holds global buffer geometry: `cell_size`, `sb_size`, `max_headroom_cells`, per-port state, and pool records.
  - `mlxsw_sp_sb_vals` is the chip-generation config bundle: pool descriptors, default pool/class mappings, multicast mappings, and per-generation defaults.
  - `mlxsw_sp_sb_ops` provides generation-specific internal buffer sizing (`mlxsw_sp1/2/3_sb_ops`).
  - `mlxsw_sp_hdroom_*()` functions maintain per-port headroom state and safely reprogram PB/priority/int-buffer state.
- Configuration model:
  - Pool defaults are table-driven (`mlxsw_sp1_sb_prs`, `mlxsw_sp2_sb_prs`, `*_cms_*`, `*_pms`, `mlxsw_sp_sb_mms`).
  - Special size sentinels `MLXSW_SP_SB_INFI` and `MLXSW_SP_SB_REST` mean “infinite” and “consume remaining cells in this direction”.
  - Dynamic thresholds are converted to/from devlink values by `mlxsw_sp_sb_threshold_in/out()` with the alpha offset macro.
- Integration role:
  - `mlxsw_sp_buffers_init()` validates firmware resources, allocates software mirrors, pushes pool/class defaults, initializes CPU-port state, and registers the devlink SB instance.
  - `mlxsw_sp_port_buffers_init()` allocates per-port headroom state, configures default headroom, then programs per-port class mappings and pool thresholds.
  - DCB and ethtool PAUSE/PFC code depend on `mlxsw_sp_hdroom_*()` and `mlxsw_sp_hdroom_configure()`.
- Dependencies: heavy coupling to `reg.h` pack/unpack helpers, `mlxsw_reg_write/query/trans_*`, devlink SB APIs, and `spectrum.h` port/core structures.
- Risks / study notes:
  - Many defaults differ between Spectrum-1 and Spectrum-2; table order must stay aligned with `pool_dess`.
  - Reconfiguration is carefully staged in `__mlxsw_sp_hdroom_configure()` to avoid transient drops; rollback paths matter.
  - CPU port is special-cased repeatedly because ingress quotas/occupancy are unsupported there.
  - Occupancy snapshot/clear batching uses `SBSR` paging and bulk transactions; off-by-one/page accounting bugs here would be hard to diagnose.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_cnt.c`
- Purpose: allocates and tracks hardware counter entries from a global counter pool, split into sub-pools for flow and RIF counters.
- Important symbols:
  - `mlxsw_sp_counter_sub_pool` describes one logical slice: entry size resource, devlink resource IDs/names, bank count, base index, occupancy.
  - `mlxsw_sp_counter_pool` owns the global bitmap allocator, lock, total occupancy, and flexible array of sub-pools.
  - Static `mlxsw_sp_counter_sub_pools[]` defines `FLOW` and `RIF` pool policies.
- Allocation model:
  - `mlxsw_sp_counter_resources_register()` registers the top-level devlink resource and sub-resources based on firmware-reported pool/bank sizes and static bank-count policy.
  - `mlxsw_sp_counter_pool_init()` reads actual resource sizes, registers occupancy callbacks, allocates the usage bitmap, and initializes sub-pool metadata.
  - `mlxsw_sp_counter_alloc()` finds a free region in the bitmap inside the selected sub-pool, reserving `entry_size` consecutive bits.
- Integration role:
  - This file is the allocator backend for modules that need counter indices, while devlink resource accounting exposes pool pressure.
  - Consumers call `mlxsw_sp_counter_alloc/free()` using `enum mlxsw_sp_counter_sub_pool_id`.
- Dependencies: firmware resources via `mlxsw_core_res_*`, devlink resource APIs, atomic counters, bitmap helpers, spinlock-protected bitmap access.
- Risks / study notes:
  - `sub_pool->size` and `entry_size` are in entry units from resources; allocator correctness depends on those units matching the bitmap semantics.
  - Sub-pools may have non-integer usable tails; the overflow guard in `mlxsw_sp_counter_alloc()` is important.
  - Resource registration assumes static bank partitioning; `WARN_ON(total_bank_config > div64_u64(pool_size, bank_size) + 1)` is a consistency check worth tracing.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_cnt.h`
- Purpose: public interface for the Spectrum counter allocator.
- Important symbols:
  - `enum mlxsw_sp_counter_sub_pool_id` declares the two caller-visible pool types: `RIF` and `FLOW`.
  - Prototypes expose allocation/free, pool init/fini, and devlink resource registration.
- Integration role: included by other Spectrum modules that need counter IDs without depending on allocator internals.
- Dependencies: pulls in `core.h` and `spectrum.h` for `mlxsw_core` / `mlxsw_sp` types.
- Risks / study notes:
  - The enum order here must remain consistent with `mlxsw_sp_counter_sub_pools[]` indexing in `spectrum_cnt.c`.
  - Interface is intentionally narrow; occupancy and resource internals stay private.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_dcb.c`
- Purpose: DCBNL implementation for ETS, APP/DSCP trust, max-rate, PFC, and buffer programming on Spectrum ports.
- Important flows:
  - ETS: `mlxsw_sp_dcbnl_ieee_setets()` validates the user model, programs egress scheduling via `mlxsw_sp_port_ets_set()`, updates prio→TC mapping, then reconfigures ingress headroom based on the new buffer mapping.
  - APP: `mlxsw_sp_port_dcb_app_update()` derives default priority and DSCP/prio maps, programs QPDP/QPDPM/QPDSM, and toggles trust state through QPTS/QRWE.
  - PFC: `mlxsw_sp_dcbnl_ieee_setpfc()` updates headroom losslessness/delay first, then writes PFCC; rollback restores old headroom on failure.
  - Buffer API: `dcbnl_getbuffer/setbuffer` exposes/updates software headroom state when the port is in `MLXSW_SP_HDROOM_MODE_TC`.
- Important state:
  - Uses `mlxsw_sp_port->dcb.{ets,maxrate,pfc,trust_state}`.
  - Reuses `struct mlxsw_sp_hdroom` and buffer helpers from `spectrum_buffers.c`.
- Integration role:
  - Bridges Linux DCBNL operations to Spectrum registers and buffer/headroom programming.
  - `mlxsw_sp_port_dcb_init()` allocates per-port DCB objects and attaches `mlxsw_sp_dcbnl_ops` to `net_device`.
- Dependencies: DCBNL helpers (`dcb_ieee_*`), Spectrum register writers, port scheduling helpers, and buffer/headroom routines.
- Risks / study notes:
  - Several paths are multi-step and only partially rollback; the ordering reflects real HW dependencies.
  - APP support is intentionally limited to DSCP and EtherType selector with protocol `0`; unsupported combinations fail early.
  - PAUSE/PFC mutual exclusion is enforced both here and in ethtool code; headroom logic is shared.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_dpipe.c`
- Purpose: devlink dpipe exposure for selected router pipeline tables: ERIF, IPv4 host, IPv6 host, and adjacency.
- Important symbols/configuration:
  - Defines custom metadata header `mlxsw_meta` with fields like `erif_port`, `l3_forward`, `adj_index`, `adj_hash_index`.
  - Registers devlink headers in `mlxsw_sp_dpipe_init()`, then per-table ops with match/action/entry dump callbacks.
  - Table names come from `spectrum_dpipe.h`: `mlxsw_erif`, `mlxsw_host4`, `mlxsw_host6`, `mlxsw_adj`.
- Table roles:
  - ERIF table enumerates routed interfaces and optional egress RIF counters.
  - HOST4/HOST6 tables dump neighbor-host entries keyed by `{RIF, DIP}` with destination MAC action and optional neighbor counters.
  - ADJ table dumps nexthop adjacency programming keyed by adjacency metadata and actioning DMAC / ERIF.
- Dependencies:
  - Router-layer iterators and accessors from `spectrum_router.h` (`mlxsw_sp_rif_*`, `mlxsw_sp_neigh_*`, `mlxsw_sp_nexthop_*`).
  - Devlink dpipe APIs for headers, tables, dump contexts, actions, and matches.
  - Uses `router->lock` for stable dumps and counter toggling.
- Integration role:
  - Read-mostly introspection surface for devlink users; counter enable/disable callbacks also trigger hardware counter allocation/update for RIFs, neighbors, and nexthops.
- Risks / study notes:
  - Entry dump code handles `-EMSGSIZE` by chunking and restarting; the skip/count bookkeeping is subtle, especially for nested neighbor iteration.
  - Allocation of `devlink_dpipe_value.value` buffers is manual; cleanup relies on `devlink_dpipe_entry_clear()`.
  - Several dump paths ignore `counters_enabled` when filling entries, but still query counters opportunistically.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_dpipe.h`
- Purpose: small public header for dpipe init/fini and exported table-name constants.
- Important symbols:
  - `mlxsw_sp_dpipe_init()` / `mlxsw_sp_dpipe_fini()`
  - `MLXSW_SP_DPIPE_TABLE_NAME_{ERIF,HOST4,HOST6,ADJ}`
- Integration role: lets other Spectrum code initialize dpipe support and reuse stable devlink table names.
- Risks / study notes:
  - Include guard is `_MLXSW_PIPELINE_H_`, not a file-matching name; harmless but worth noting when grepping.
  - No structure declarations here; all implementation detail remains in `spectrum_dpipe.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ethtool.c`
- Purpose: ethtool implementation for Spectrum ports plus port-type/speed translation tables for PTYS/PTYS_EXT register formats.
- Major functional areas visible here:
  - Driver/module info, module EEPROM/page access, module reset/power mode, timestamp info, and physical-ID LED control.
  - Link diagnostics via `mlxsw_sp_port_get_link_ext_state()`, translating PDDR troubleshooting opcodes to ethtool extended link states/substates.
  - Pause configuration with headroom updates and rollback (`mlxsw_sp_port_set_pauseparam()`), sharing the same headroom machinery as DCB/PFC.
  - Port statistics plumbing: string tables, raw PPCNT-group decoding, unit conversion from cells to bytes for selected TC counters, and transceiver overheat environment stats.
  - Link settings get/set via `mlxsw_sp_port_type_speed_ops`, which abstract per-generation PTYS encoding/decoding.
- Important symbols/configuration:
  - `mlxsw_sp_port_ethtool_ops` is the exported ops table.
  - `mlxsw_sp{1,2}_port_type_speed_ops` define the translation strategy for Spectrum-1 legacy PTYS and Spectrum-2 extended PTYS.
  - Large static tables map register protocol bits to ethtool link-mode bits, speeds, and lane widths.
- Dependencies:
  - Register access (`PDDR`, `PFCC`, `PPCNT`, `PTYS`, `MLCR`), environment helpers from `core_env.h`, and PTP hooks from `mlxsw_sp->ptp_ops`.
  - `spectrum_buffers.c` headroom helpers are used for PAUSE handling.
- Integration role:
  - This is the user-facing ethtool control surface for link modes, optics EEPROM/power, MAC/PHY/RMON stats, and pause settings.
  - The `port_type_speed_ops` abstraction hides generation differences from higher-level ethtool paths.
- Risks / study notes:
  - `MLXSW_SP_PORT_ETHTOOL_STATS_LEN` excludes PTP counts, and `get_sset_count()` adds them dynamically; callers must track that split.
  - `mlxsw_sp2_from_ptys_link_mode()` uses `link.mask_ethtool[1]` when populating params; because arrays vary in length, this is a hotspot worth auditing carefully.
  - Pause changes reprogram headroom before PFCC write and roll back on failure; consistency with DCB/PFC paths matters.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_fid.c`
- Purpose: central FID/rFID lifecycle, lookup, flooding, VLAN/VNI mapping, and per-port `{Port, VID} -> FID` management for multiple bridge/flooding modes.
- Core model:
  - `mlxsw_sp_fid` is the common object with refcounting, FID index/offset, optional RIF, optional VNI/NVE state, and ordered `port_vid_list`.
  - `mlxsw_sp_fid_family` is the per-type strategy object: index allocation, configure/deconfigure, compare, map/unmap, VNI/NVE handling, flood-table setup, and optional per-port RFID initialization.
  - `mlxsw_sp_fid_core` owns global lookup tables (`fid_ht`, `vni_ht`), family registry, and per-port virtual-mode mapping counts.
- Supported families visible here:
  - 802.1Q VLAN FIDs, 802.1D bridge FIDs, dummy FID, and router FIDs (rFIDs).
  - Separate templates exist for Spectrum-1, Spectrum-2 controlled flooding, and Spectrum-2 CFF mode.
- Important integration behavior:
  - `mlxsw_sp_fid_get()/put()` create, configure, hash-register, refcount, and destroy FIDs.
  - RIF attach/detach (`mlxsw_sp_fid_rif_set/unset()`) updates SFMR, SVFA, and REIV programming so ingress/egress VID mappings reflect the active router interface.
  - Flood membership is abstracted through flood profiles and PGT mids; controlled mode and CFF compute mids differently.
  - Per-port VID mapping may transition ports between regular VLAN mode and “virtual port” mode depending on whether port-specific FID mappings are active.
- Dependencies:
  - Strong coupling to router objects (`mlxsw_sp_rif`, nexthop/NVE helpers), switch register programming (`SFMR`, `SVFA`, `SMPE`, `REIV`, `SFGC`, `SFFP`), PGT allocator/helpers, and Linux bridge/VLAN helpers.
  - Uses `rhashtable`, `refcount_t`, lists, bitmaps.
- Risks / study notes:
  - This file is strategy-heavy; understanding `ops` differences between controlled and CFF modes is essential.
  - Port mode transitions (`mlxsw_sp_port_vp_mode_trans()` / `_vlan_mode_trans()`) are rollback-sensitive and interleave mapping state with hardware mode.
  - VNI and NVE flood index state are mirrored in both software flags and hardware tables; failure paths carefully undo hash insertion and register writes.
  - Flood-table sizing and base computation differ materially for 802.1D/802.1Q families vs rFIDs, especially under CFF.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_flow.c`
- Purpose: tc block binding layer for Spectrum flower and matchall offload, tracking per-block bindings and dispatching classifier callbacks.
- Important symbols:
  - `mlxsw_sp_flow_block_create/destroy()` manage the software block object with binding list, mall list, owning `mlxsw_sp`, and `net`.
  - `mlxsw_sp_flow_block_bind/unbind()` attach a shared flow block to a specific port/direction and optionally bind an ACL ruleset if one already exists.
  - `mlxsw_sp_flow_block_cb()` dispatches tc setup requests to `mlxsw_sp_mall_*` or `mlxsw_sp_flower_*`.
  - Global `mlxsw_sp_block_cb_list` is the driver callback list exposed to tc block infrastructure.
- Integration role:
  - `mlxsw_sp_setup_tc_block_clsact()` is the entry point for ingress/egress clsact block bind/unbind on a port.
  - Flow blocks can be shared across ports; binding records keep per-port directionality while a single tc block callback owns the shared object.
  - ACL ruleset binding is conditional on block state (`ruleset_zero`), while MALL binding is always attempted first.
- Dependencies: Linux flow block / tc offload APIs, Spectrum ACL/flower/mall subsystems, `netlink_ext_ack` for direction-specific blocker messages.
- Risks / study notes:
  - Binding validation rejects ingress or egress attachment if the block already contains unsupported rules for that direction.
  - Lifetime spans both tc block callback refcounting and internal binding list membership; unbind paths must keep them in sync.
  - `mlxsw_sp_setup_tc_block_unbind()` only removes callback registration when the shared block refcount drops to zero.

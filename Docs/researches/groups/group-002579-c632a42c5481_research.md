## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/resources.h`
- Purpose: central resource-ID translation layer between driver-internal `enum mlxsw_res_id` values and hardware resource numeric IDs returned by firmware / registers.
- Important symbols:
  - `enum mlxsw_res_id` defines queried resources such as KVD sizes, ACL capacities, counters, LAG, RIF, NVE, plus internal-only derived sizes (`KVD_SINGLE_SIZE`, `KVD_DOUBLE_SIZE`, `KVD_LINEAR_SIZE`).
  - `static u16 mlxsw_res_ids[]` maps enum positions to hardware IDs; internal-only resources intentionally have no mapping entry.
  - `struct mlxsw_res` stores `valid[]` and `values[]` arrays indexed by `mlxsw_res_id`.
  - Access helpers/macros: `mlxsw_res_valid/get/set/parse()` and `MLXSW_RES_*` wrappers.
- Dependencies: Linux core types/macros from `<linux/kernel.h>` and `<linux/types.h>`; `ARRAY_SIZE()` and `WARN_ON()` are used in parsing/access paths.
- Integration role: other Spectrum code uses resource validity/value checks before enabling features, sizing KVD partitions, programming policers, registering devlink resources, and allocating tables.
- Risks:
  - `mlxsw_res_parse()` does linear search over `mlxsw_res_ids[]`; acceptable for init-time parsing but not designed for hot paths.
  - Missing mapping entries are silently ignored by `mlxsw_res_parse()`, so unsupported/new HW resources do not surface unless callers explicitly require validity.
  - `mlxsw_res_get()` only warns on invalid access and returns `0`, so misuse can degrade into incorrect sizing rather than hard failure.
- Study notes: internal resources are deliberately software-derived, so any logic relying on them must ensure they are populated elsewhere and not expected from hardware parsing.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum.c`
- Purpose: main Mellanox Spectrum driver implementation for Spectrum 1/2/3/4 ASICs, covering device init/fini, port lifecycle, TX/RX paths, traps/events, LAG, VLAN/STP/PTP handling, devlink resources, and netdevice topology reactions.
- Important symbols/configuration:
  - Firmware/version constants and per-generation `mlxsw_fw_rev` / firmware filename macros.
  - Per-generation init tables: `mlxsw_sp1_init()`..`mlxsw_sp4_init()` populate ops pointers (`kvdl_ops`, `acl_tcam_ops`, `ptp_ops`, `router_ops`, etc.) before calling common `mlxsw_sp_init()`.
  - `mlxsw_sp_init()` is the main subsystem bring-up chain: base MAC, KVDL, PGT, LAG, FID core, policers, traps, buffers, span, switchdev, counters, AFA, IPv6 address table, NVE, ACL, router, PTP, notifier, dpipe, sampling table, then port creation.
  - `mlxsw_sp_port_create()/remove()` implement per-port provisioning/teardown: module mapping, SWID, netdev allocation, MTU/buffer/ETS/DCB/FID/qdisc/NVE/default VLAN/PTP/stats registration.
  - Netdevice integration is routed through `mlxsw_sp_netdevice_event()` and helpers that validate/reflect bridge, LAG, VLAN, OVS, macvlan, and vxlan topology changes.
  - `mlxsw_driver` instances (`mlxsw_sp1_driver`..`mlxsw_sp4_driver`) bind common callbacks into core and pair with PCI ID tables in module init/exit.
- Dependencies: dense coupling to mlxsw core/register/environment layers (`core.h`, `reg.h`, `core_env.h`, `trap.h`, `txheader.h`), plus many Spectrum-specific subsystems declared in `spectrum.h` and sibling C files.
- Integration role:
  - Acts as the top-level orchestrator connecting hardware register programming to Linux `net_device`, switchdev, devlink, TC offload, PTP, and notifier ecosystems.
  - Selects ASIC-generation-specific behavior via ops tables while preserving a common lifecycle.
  - Exposes reusable helpers used elsewhere, e.g. flow counters, VLAN creation, parsing depth changes, and lower-device resolution.
- Risks:
  - Error-unwind paths are long and subsystem ordering is critical; regressions here can leak hardware state or partially initialized software objects.
  - Many hardware programming helpers ignore rollback failures on cleanup paths, so recovery is best-effort.
  - Asynchronous work (`periodic_hw_stats`, port mapping events, PTP shaper work) interacts with unregister/remove flows and depends on cancellation discipline.
  - Resource validity checks are inconsistent: some features hard-fail when a resource is absent, others fall back or assume defaults.
  - LAG/bridge/VLAN/OVS validation logic is topology-sensitive and easy to regress because behavior is distributed across multiple notifier paths.
- Study notes:
  - Read in layers: common init/fini, port lifecycle, netdev notifier logic, then per-generation driver registration.
  - Port mapping events (`PMLPE`) only appear for Spectrum-2+ listener tables, which is one visible generation split.
  - Devlink resource registration and KVD sizing logic near the end tie directly back to `resources.h` and `spectrum*_kvdl.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum.h`
- Purpose: umbrella public header for the Spectrum driver family; defines core driver state, port/VLAN/statistics structures, resource IDs/names, subsystem ops interfaces, and cross-file function contracts.
- Important symbols/configuration:
  - Resource naming and `enum mlxsw_sp_resource_id` extend core devlink resource IDs with Spectrum-specific KVD, span, counters, policers, RIF, and port-range resources.
  - `struct mlxsw_sp` is the top-level device object aggregating ports, resource managers, ops tables, hash tables, parser settings, and generation-specific capabilities like `pgt_smpe_index_valid`.
  - `struct mlxsw_sp_port` captures netdev binding, per-CPU stats, VLAN list, flow blocks, PTP state, DCB/ETS state, buffer headroom, LAG membership, and module mapping.
  - Ops vtables (`mlxsw_sp_ptp_ops`, `mlxsw_sp_kvdl_ops`, `mlxsw_sp_acl_tcam_ops`, `mlxsw_sp_router_ops`, `mlxsw_sp_mall_ops`, etc.) are the main abstraction boundary between common code and generation-specific implementations.
  - Inline helpers cover VXLAN bridge checks, ECN decapsulation handling, lower-device lookup helpers, LAG membership lookup, VLAN lookup, and parser/network namespace access.
- Dependencies: Linux networking headers (`netdevice`, bridge/VLAN, psample, flow offload, VXLAN, ECN), mlxsw core/ACL/register headers, and many forward declarations for sibling subsystems.
- Integration role:
  - Serves as the shared ABI within the driver directory; most `.c` files depend on the structure layouts and vtable contracts declared here.
  - Encodes subsystem ordering assumptions indirectly through which objects live in `struct mlxsw_sp` and what init/fini calls are available.
- Risks:
  - Large shared structs like `mlxsw_sp` and `mlxsw_sp_port` are high-churn coordination points; field ordering and lifetime assumptions matter across many files.
  - Inline helpers assume callers respect external locking/RCU/netdevice invariants; the header does not enforce them.
  - Some APIs expose raw indices/IDs (`fid`, `kvdl`, `policer`, `lag_id`) without typed wrappers, making cross-subsystem misuse possible.
- Study notes:
  - This header is the best map of subsystem boundaries: KVDL, ACL, NVE, FID, policers, PGT, buffers, port-range, switchdev, router, trap.
  - Generation differences are mostly expressed as alternative ops objects exported here and selected in `spectrum.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum1_acl_tcam.c`
- Purpose: Spectrum-1 ACL TCAM backend built on the compact TCAM (`ctcam`) layer, with a synthetic catchall rule per region and hardware activity reads via `PTCE2`.
- Important symbols:
  - Private wrappers `mlxsw_sp1_acl_tcam_region/chunk/entry` embed `mlxsw_sp_acl_ctcam_*` objects.
  - `mlxsw_sp1_acl_ctcam_region_ops` provides no-op `entry_insert/remove`, indicating Spectrum-1 does not need per-entry ERP-mask style bookkeeping here.
  - `mlxsw_sp1_acl_ctcam_region_catchall_add()` creates a lowest-priority continue rule so the region always has a fallback entry.
  - `mlxsw_sp1_acl_tcam_entry_action_replace()` returns `-EOPNOTSUPP`; action changes apparently require delete/re-add at higher layers.
  - Activity is fetched by querying `PTCE2` with clear-on-read semantics using the entry offset.
- Dependencies: common ACL rule builder APIs (`mlxsw_sp_acl_rulei_*`), compact TCAM helpers from `spectrum_acl_tcam.h`, and register access via `reg.h`.
- Integration role: plugged into `mlxsw_sp1_init()` through `mlxsw_sp1_acl_tcam_ops`, supplying region/chunk/entry lifecycle for Spectrum-1 ACL offload.
- Risks:
  - Catchall rule is mandatory region scaffolding; failures there abort region init.
  - Clear-on-read activity queries can consume hardware state, so polling behavior matters to higher layers.
  - Unsupported action replacement may impose more disruptive rule update flows than newer ASIC backends.
- Study notes: compared with Spectrum-2, this backend is much simpler: no A-TCAM region manager, no ERP mask management, and no action-block activity probing.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum1_kvdl.c`
- Purpose: Spectrum-1 KVD linear allocator, partitioning the linear KVD space into fixed-size allocation classes and exposing occupancy to devlink resources.
- Important symbols/configuration:
  - Fixed partition layout: `SINGLE` (1-entry allocs), `CHUNKS` (32-entry allocs), `LARGE_CHUNKS` (512-entry allocs) over the linear KVD range.
  - `struct mlxsw_sp1_kvdl_part_info` describes index range, allocation quantum, and child devlink resource ID per partition.
  - `mlxsw_sp1_kvdl_alloc_size_part()` chooses the smallest partition whose allocation size can satisfy the requested entry count.
  - `mlxsw_sp1_kvdl_part_init()` optionally resizes partitions from devlink resource sizes; absent overrides preserve compiled defaults.
  - Occupancy callbacks (`mlxsw_sp1_kvdl_*_occ_get`) register against devlink resources for total linear and per-partition usage reporting.
- Dependencies: Spectrum resource IDs/names from `spectrum.h`, devlink resource sizing/occupancy APIs via core helpers, and Linux bitmap operations.
- Integration role:
  - Selected by `mlxsw_sp1_init()` as `kvdl_ops`.
  - Works with Spectrum-1 resource registration logic in `spectrum.c` and child-resource registration in `mlxsw_sp1_kvdl_resources_register()`.
- Risks:
  - Fragmentation is structural: large requests can only fit partitions with sufficient allocation quantum, while smaller partitions cannot coalesce.
  - `free()` identifies the partition solely by index range; invalid indices are ignored.
  - Devlink-driven resizing rewrites partition boundaries sequentially, so mis-sized child resources could distort the assumed compiled layout.
- Study notes:
  - This allocator is software-only bitmap management; unlike Spectrum-2 it does not synchronize frees with firmware via an explicit delete register.
  - The per-partition devlink resources directly explain the `linear/singles/chunks/large_chunks` resource hierarchy declared in `spectrum.h`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum1_mr_tcam.c`
- Purpose: Spectrum-1 multicast-router TCAM backend, maintaining ordered IPv4/IPv6 multicast route tables using `parman` and hardware `RTAR/RRCR/RMFT2` registers.
- Important symbols:
  - `struct mlxsw_sp1_mr_tcam_region` holds per-protocol region state: key type, `parman`, and per-priority buckets.
  - `mlxsw_sp1_mr_tcam_route_replace()` writes IPv4 or IPv6 multicast match/action entries with `RMFT2`.
  - `parman` is used to allocate ordered rule indices by multicast route priority (`SG`, `STARG`, `CATCHALL`) and to move entries during resize/repack.
  - Region allocation/resizing/freeing goes through `RTAR`; compaction/moves go through `RRCR`.
  - `mlxsw_sp1_mr_tcam_init()` creates two separate regions, one per L3 protocol.
- Dependencies: Linux `parman`, Spectrum MR abstractions from `spectrum_mr.h`, AFA action blocks, register access, and ACL resource validity checks (`ACL_MAX_TCAM_RULES`).
- Integration role: installed via `mlxsw_sp1_mr_tcam_ops` in `mlxsw_sp1_init()` to back multicast routing rule programming.
- Risks:
  - Correctness depends on `parman` move callbacks keeping hardware indices synchronized during reordering.
  - Region resize hard-fails above `ACL_MAX_TCAM_RULES`; capacity pressure can block route insertion.
  - IPv4/IPv6 use separate hardware regions, so resource pressure and ordering are per-protocol, not shared.
- Study notes: this file is a clean example of the driver’s pattern for “ordered hardware table + software position manager + per-generation register encoding.”

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum2_acl_tcam.c`
- Purpose: Spectrum-2+ ACL TCAM backend using the advanced TCAM (`atcam`) layer, default action-set reservation in KVDL, ERP mask management, and action-block-based activity queries.
- Important symbols/configuration:
  - `struct mlxsw_sp2_acl_tcam` owns an `atcam` instance plus reserved KVDL action-set space (`kvdl_index`, `kvdl_count`).
  - `mlxsw_sp2_acl_tcam_init()` reserves KVDL `ACTSET` entries, builds a default “continue” flex action block, programs `PEFA` for each host-visible region, and sets `PGCR` to the default-action base.
  - Region wrapper `mlxsw_sp2_acl_tcam_region` delegates to `mlxsw_sp_acl_atcam_region_*`.
  - `mlxsw_sp2_acl_ctcam_region_entry_insert/remove()` acquire and release ERP masks per entry via `mlxsw_sp_acl_erp_mask_get/put`.
  - Entry activity uses `mlxsw_afa_block_activity_get()` rather than direct TCAM register reads.
- Dependencies: `spectrum_acl_tcam.h` A-TCAM/compact-TCAM glue, flex action infrastructure (`core_acl_flex_actions.h`), KVDL allocator, and PEFA/PGCR registers.
- Integration role: selected for Spectrum-2 and newer init paths, giving newer ASICs richer TCAM region management, mask sharing, rehash hints, and in-place action replacement.
- Risks:
  - Default-action KVDL reservation size depends on either `_tcam->max_regions` or `ACL_MAX_DEFAULT_ACTIONS`; mismatch with hardware expectations would affect hidden/internal regions.
  - Init has several hardware-programming steps before `atcam` init completes, so unwind correctness matters.
  - Activity reporting depends on action blocks; stale or replaced `act_block` pointers would break stats/activity semantics.
- Study notes:
  - This backend is substantially more stateful than Spectrum-1: KVDL-resident default actions, ERP mask interning, rehash hints, and action replacement support are the key upgrades.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum2_kvdl.c`
- Purpose: Spectrum-2+ KVD linear allocator driven by hardware resource capacities rather than fixed partitions, with per-entry-type bitmaps and firmware-assisted free/delete.
- Important symbols/configuration:
  - `mlxsw_sp2_kvdl_parts_info[]` maps each `mlxsw_sp_kvdl_entry_type` to a hardware resource type byte plus two resource IDs: one for usage bitmap size and one for represented index range.
  - `struct mlxsw_sp2_kvdl_part` tracks `usage_bit_count`, `indexes_per_usage_bit`, round-robin-ish `last_allocated_bit`, and a bitmap.
  - `mlxsw_sp2_kvdl_part_alloc()` allocates contiguous free usage bits; allocation size is `entry_count * mlxsw_sp_kvdl_entry_size(type)`.
  - `mlxsw_sp2_kvdl_rec_del()` programs `IEDR` on free, so software release is synchronized with firmware KVD linear record deletion.
  - `alloc_size_query()` is trivial: requested count equals allocated count.
- Dependencies: resource access through `core.h`/`resources.h`, register programming via `reg.h`, and type/entry sizing from `spectrum.h`.
- Integration role:
  - Selected by Spectrum-2/3/4 init paths as the common KVDL backend.
  - Consumes hardware-advertised resource capacities populated through `resources.h` parsing and used by common resource registration in `spectrum.c`.
- Risks:
  - Allocation uses a bitmap search with wraparound and contiguous-bit requirement; fragmentation can cause `-ENOBUFS` despite total free capacity.
  - `free()` silently returns if firmware `IEDR` delete fails, leaving software bitmap state unchanged and risking leaks.
  - `indexes_per_usage_bit = index_range / usage_bit_count` assumes exact divisibility and correct resource reporting from hardware.
- Study notes:
  - Unlike Spectrum-1, there is no fixed software partition geometry; resource-defined partition sizes let the same allocator adapt across newer ASICs.
  - The `res_type` field is the ABI-critical bridge from abstract entry types to firmware delete records.

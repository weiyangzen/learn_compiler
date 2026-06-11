## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum2_mr_tcam.c`
- Purpose: Spectrum-2 multicast-router TCAM backend. It owns IPv4/IPv6 MR ACL rulesets, binds their ACL group IDs to multicast-router hardware, and exposes `mlxsw_sp2_mr_tcam_ops`.
- Important symbols: `struct mlxsw_sp2_mr_tcam` stores `flow_block` plus `ruleset4`/`ruleset6`; `mlxsw_sp2_mr_tcam_bind_group()` programs `PEMRBT`; `mlxsw_sp2_mr_tcam_rule_parse4/6()` map MR route keys into AFK elements; route ops create, destroy, and action-update ACL rules keyed by `route_priv`.
- Dependencies/integration: builds directly on generic ACL APIs from `spectrum_acl.c` and MR profile support in `spectrum_acl_tcam.c`; key fields rely on AFK element definitions from flex-key support; hardware programming goes through `mlxsw_reg_write()`.
- Risks: protocol switches fall through to `NULL`/`WARN_ON`; IPv6 VRID and address slicing is manual and hardware-layout-sensitive; `route_update()` depends on `route_create()` having already stored `mr_route->mr_tcam`; no tests are visible here, so correctness is mostly in register and key-field alignment.
- Study notes: note the ordering rule in init: rulesets are allocated first, then groups are bound before routes are inserted. IPv4 uses one VRID field, IPv6 splits VRID across three elements.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl.c`
- Purpose: top-level ACL manager for Spectrum. It owns global ACL state, ruleset/rule lifetime, hardware action-builder helpers, periodic activity polling, and statistics collection.
- Important symbols: `struct mlxsw_sp_acl`, `struct mlxsw_sp_acl_ruleset`, and `struct mlxsw_sp_acl_rule`; rulesets are refcounted and stored in `ruleset_ht`, per-ruleset rules live in `rule_ht`; `mlxsw_sp_acl_rulei_*` helpers fill match keys and append actions; `mlxsw_sp{1,2}_acl_rulei_ops` split generation-specific mangle support.
- Dependencies/integration: delegates profile-specific behavior through `struct mlxsw_sp_acl_profile_ops` from `spectrum_acl_tcam.c`; uses AFA for action blocks, AFK for key values, flow counters/policers for stats, and flow blocks for port binding. Chain-0 singular rulesets are auto-bound to devices when the first rule is added.
- Risks: `mlxsw_sp_acl_rule_action_replace()` overwrites `rulei->act_block` in place, so ownership/lifetime of replacement AFA blocks must be correct elsewhere; mirror/sample actions require exactly one bound source; Spectrum-2 IPv6 mangle handling is stateful and order-dependent, so malformed action ordering is rejected.
- Study notes: the file is both lifecycle and policy glue. Read it together with `spectrum_acl_tcam.c`: this file decides when profile ops are invoked, while TCAM backends decide how rulesets/rules are materialized in hardware.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_atcam.c`
- Purpose: adaptive-TCAM backend for regions that can store rules either in A-TCAM or spill them into C-TCAM. It also manages large-key IDs for 12KB regions.
- Important symbols: region-type-specific `mlxsw_sp_acl_atcam_region_ops`; `mlxsw_sp_acl_atcam_lkey_id` for shared large-key IDs; `__mlxsw_sp_acl_atcam_entry_add()` encodes the key, acquires an ERP mask and delta info, inserts into `entries_ht`, updates Bloom filter state, and writes `PTCE3`; public add/delete/action-replace switch between A-TCAM and C-TCAM via `mlxsw_sp_acl_atcam_is_centry()`.
- Dependencies/integration: depends on AFK encoding, ERP mask/delta services from `spectrum_acl_erp.c`, Bloom filter programming from `spectrum_acl_bloom_filter.c`, and C-TCAM fallback from `spectrum_acl_ctcam.c`.
- Risks: fallback-to-C-TCAM is broad: duplicate-key or capacity-related A-TCAM failures both spill if C-TCAM accepts them; `region_associate()` hardcodes a 3x mapping (`region_id * 3`) under the assumption of 12 key blocks; large-key refcount correctness is critical because `PTCE3` writes encode “shared large key” state from `refcnt`.
- Study notes: the core flow is “encode key/mask -> choose ERP root/delta -> clear delta bits from key -> try A-TCAM -> spill to C-TCAM if needed”. The delta-clearing step is central to deduplicating equivalent A-TCAM entries.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_bloom_filter.c`
- Purpose: hardware Bloom-filter index calculation and programming for ACL ERP banks, with separate algorithms for Spectrum-2/3 and Spectrum-4.
- Important symbols: `struct mlxsw_sp_acl_bf` stores per-bank refcounts; `mlxsw_sp2_acl_bf_index_get()` and `mlxsw_sp4_acl_bf_index_get()` hash encoded entry keys; `mlxsw_sp_acl_bf_entry_add/del()` update hardware `PEABFE` entries only on first/last reference.
- Dependencies/integration: called by ERP/A-TCAM code when eRP tables are active; depends on `mlxsw_sp->acl_bf_ops` to choose generation-specific hashing; uses encoded A-TCAM keys and region/eRP IDs as Bloom-filter input.
- Risks: deletion ignores `mlxsw_reg_write()` failure, so software state can diverge silently from hardware; `right_shift_array()` relies on chunk-to-chunk contiguous storage and intentionally touches `arr[i + 1]`, which is subtle but documented; hash layout constants are effectively hardware ABI.
- Study notes: the key construction logic matters as much as the CRC tables. For Spectrum-4, the extra right shifts compensate for packing 14 bits of IDs into padding-free chunks.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_ctcam.c`
- Purpose: classic TCAM backend utilities for region resize/move, priority placement, and entry programming using `PTCE2`.
- Important symbols: `mlxsw_sp_acl_ctcam_region_resize()` and `_move()` drive `PTAR`/`PRCR`; `mlxsw_sp_acl_ctcam_region_entry_insert()` encodes key/mask, asks region-specific ops to reserve placement, copies the first action set inline, and writes the entry; `parman` manages sorted indices and triggers resize/move callbacks.
- Dependencies/integration: used directly by C-TCAM backends and as spillover target from A-TCAM; relies on AFK encoding, AFA first-action-set extraction, and `parman` for ordered placement.
- Risks: hardware move/remove helpers do not surface write failures; add/remove ordering must stay consistent with `parman` indices or hardware offsets drift; `fillup_priority` changes whether logical priority is converted into hardware priority or zeroed.
- Study notes: this file is intentionally thin. Most policy lives above it; this layer mostly turns “sorted entry at index N” into hardware register writes.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_erp.c`
- Purpose: manages eRP masks, eRP tables, master masks, mask deduplication, mask deltas, Bloom-filter coordination, and region rehash hints for A-TCAM regions.
- Important symbols: `struct mlxsw_sp_acl_erp_core` owns global ERP resources; `struct mlxsw_sp_acl_erp_table` is the per-region state machine; `erp_no_mask_ops`/`erp_single_mask_ops`/`erp_two_masks_ops`/`erp_multiple_masks_ops` encode transitions between master-mask-only mode and full eRP-table mode; `objagg` deduplicates `mlxsw_sp_acl_erp_key` roots and optional `mlxsw_sp_acl_erp_delta`.
- Dependencies/integration: tightly coupled to A-TCAM regions, Bloom filters, and hardware `PERCR`/`PERPT`/`PERERP` registers; uses `gen_pool` for ERP table space and `objagg` for root/delta sharing; rehash hints are exported back to A-TCAM/TCAM migration logic.
- Risks: the transition logic is subtle, especially around the second mask, C-TCAM-only masks, delta introduction/removal, and rollback on partial failures; delta support only accepts a very constrained “up to 8 consecutive added bits” difference, so unsupported mask relationships fail aggregation; many paths update both software counts/bitmaps and hardware tables, so cleanup ordering is easy to get wrong.
- Study notes: read this as a state machine, not a bag of helpers. The key ideas are: first A-TCAM mask can live in the region master mask; more masks, C-TCAM masks, or deltas force use of an eRP table; Bloom-filter population tracks only when the table is actually in use.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_flex_actions.c`
- Purpose: Spectrum-specific adapter between generic ACL flex-action encoding and concrete hardware resources such as KVDL action sets, mirror/span sessions, policers, counters, and samplers.
- Important symbols: `mlxsw_sp_act_kvdl_set_add()` allocates non-inline action sets in KVDL and writes `PEFA`; `mlxsw_sp_act_kvdl_fwd_entry_add()` writes `PPBS`; `mlxsw_sp_act_mirror_add/del()` and sampler helpers acquire/release SPAN resources; `mlxsw_sp{1,2}_act_afa_ops` publish generation-specific capabilities.
- Dependencies/integration: consumed by `mlxsw_afa_create()` in `mlxsw_sp_afa_init()`; hooks into KVDL, flow counters, policers, span, and sampling subsystems. Spectrum-2 sets `.dummy_first_set = true`, matching its action-set handling.
- Risks: resource pairing is strict; failures after partial acquisition must unwind in the right order; Spectrum-1 exposes unsupported operations by returning `-EOPNOTSUPP`; activity queries for action sets only exist on Spectrum-2 via `PEFA` query.
- Study notes: the main conceptual split is inline first action set vs KVDL-resident follow-on sets. That distinction propagates into TCAM programming elsewhere.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_flex_actions.h`
- Purpose: minimal header exposing ACL flex-action subsystem init/fini for Spectrum.
- Important symbols: `mlxsw_sp_afa_init()` and `mlxsw_sp_afa_fini()`.
- Dependencies/integration: includes `spectrum.h`; acts as the public entry point for wiring `mlxsw_sp->afa`.
- Risks: no behavior here, but the header is part of the internal ABI between driver modules, so signature changes ripple widely.
- Study notes: useful mainly as the inclusion boundary for the implementation in `spectrum_acl_flex_actions.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_flex_keys.c`
- Purpose: defines hardware flex-key block layouts and AFK encoding ops for Spectrum-1, Spectrum-2, and Spectrum-4.
- Important symbols: per-generation `mlxsw_afk_block` tables map semantic elements such as MAC/IP/VRF/L4 fields onto block encodings; `mlxsw_sp1_afk_ops`, `mlxsw_sp2_afk_ops`, and `mlxsw_sp4_afk_ops` publish encode/clear implementations; Spectrum-2/4 use packed 36-bit block placement via `mlxsw_sp2_afk_blocks_layout`.
- Dependencies/integration: consumed by `mlxsw_afk_create()` and every rule/key encoder in the ACL stack; element names must match `core_acl_flex_keys.h` semantics and hardware register layouts.
- Risks: these offsets, widths, and block IDs are hardware-contract code; subtle mistakes would silently corrupt matching behavior. Generation differences matter: VRID width, source-port encoding, and high-entropy block selection vary between Spectrum-2 and Spectrum-4.
- Study notes: separate “which fields exist in a block” from “how blocks are packed into the final encoded key”. Spectrum-4 reuses Spectrum-2 block packing but swaps in a different block catalog.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_tcam.c`
- Purpose: central virtual-TCAM orchestrator. It manages ACL groups, virtual regions/chunks/entries, region allocation, port binding, rehash/migration, and profile-specific glue for flower and multicast-router ACL users.
- Important symbols: `mlxsw_sp_acl_tcam_priority_get()` inverts Linux priorities into hardware priorities; `mlxsw_sp_acl_tcam_group_*` manage `PAGT`/`PPBT`; `vgroup`/`vregion`/`vchunk`/`ventry` objects virtualize region sharing and per-priority chunking; delayed-work rehash migrates entire virtual regions between backing regions using hints from backend ops; `mlxsw_sp_acl_tcam_flower_ops` and `_mr_ops` expose profile implementations.
- Dependencies/integration: sits beneath `spectrum_acl.c` rulesets and above backend-specific region/chunk/entry ops from the active TCAM implementation; uses AFK key-info selection, devlink runtime param registration, and backend rehash hints/action replace support.
- Risks: vregion splitting when a new priority needs a superset key layout is explicitly unsupported and returns `-EOPNOTSUPP`; rehash rollback is complex and can continue asynchronously after failure; MR profile preallocates a chunk up front because the multicast-router group ID must exist before routes are added.
- Study notes: this file is the best map of the ACL architecture. Start with profile ops, then trace `ruleset_add -> vgroup -> vregion -> vchunk -> ventry -> backend entry add`. The rehash path is separate and only active for backends that supply hints.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_tcam.h`
- Purpose: internal contract header for the ACL TCAM subsystem, defining shared structs, backend ops, profile ops, constants, and helper prototypes for C-TCAM, A-TCAM, ERP, and Bloom-filter layers.
- Important symbols: `struct mlxsw_sp_acl_tcam`, `struct mlxsw_sp_acl_profile_ops`, `struct mlxsw_sp_acl_tcam_region`, `struct mlxsw_sp_acl_ctcam_*`, `struct mlxsw_sp_acl_atcam_*`, and ERP/BF interfaces. `MLXSW_SP_ACL_TCAM_MASK_LEN` derives mask size from `PTCEX` flex-key blocks.
- Dependencies/integration: every ACL TCAM implementation file in this subset includes it. The flexible-array `priv[]` members make backend-specific storage sizes part of the contract.
- Risks: this header is effectively the subsystem ABI; mismatched `*_priv_size` values or incorrect container assumptions would corrupt memory. The type graph is dense, so ownership rules are mostly implicit in naming and companion `.c` files.
- Study notes: use this file as a legend while reading the implementation files. It shows which pieces are generic orchestration versus backend-specific callbacks.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/send.c`
- Purpose: owns the HWS send path for steering rule programming: builds GTA WQEs, posts them to the SQ, polls CQ completions, retries collision cases, and maintains per-rule completion/status bookkeeping.
- Important symbols: `mlx5hws_send_add_new_dep_wqe()` / `mlx5hws_send_all_dep_wqe()` manage deferred dependent WQEs; `mlx5hws_send_engine_post_*()` is the generic WQE assembly API; `mlx5hws_send_ste()` splits one logical STE update across `rtc_0`/`rtc_1`; `hws_send_engine_update_rule()` advances rule status and cleanup; `mlx5hws_send_stes_fw()` is the firmware-command fallback path.
- Dependencies: heavy use of mlx5 SQ/CQ helpers (`mlx5_wq_cyc_*`, `mlx5_cqwq_*`, `mlx5_write64`), HW memory ordering (`dma_wmb`, `wmb`), CQE decoding, and rule/matcher/table state from `internal.h`.
- Integration role: this is the async execution engine underneath HWS rule create/update/delete/move operations; callers fill `mlx5hws_send_ste_attr`, then completion paths feed `mlx5hws_flow_op_result`.
- Risks: ring math depends on power-of-two sizing and correct `buf_mask`; error handling is stateful and subtle around `retry_id`, resize/move cleanup, and `pending_wqes`; FW fallback cannot do hardware fencing and compensates by draining the queue first; completion routing differs when `res_nb` is exhausted (`gen_comp` side queue).
- Study notes: trace `wr_priv[idx]` from post to CQ poll, especially `id/retry_id/used_id/rule/user_data/num_wqebbs`; the rule lifecycle is encoded by increment/decrement of `pending_wqes` plus status transitions on the last completion.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/send.h`
- Purpose: public contract and wire-format definitions for the HWS send engine.
- Important symbols/configuration: `MAX_WQES_PER_RULE` bounds per-rule SQ footprint; enums define WQE opcode/opmod/GTA opcode constants; `mlx5hws_wqe_ctrl_seg`, `mlx5hws_wqe_gta_ctrl_seg`, and `mlx5hws_wqe_gta_data_seg_*` describe hardware-facing layout.
- Core state structs: `mlx5hws_send_ring_sq/cq`, `mlx5hws_send_ring_priv`, `mlx5hws_send_ring_dep_wqe`, `mlx5hws_completed_poll`, `mlx5hws_send_engine`, and the post/send attribute structs.
- Dependencies: relies on many opaque mlx5 core/HWS types (`mlx5_core_dev`, `mlx5hws_rule`, `mlx5hws_context`, `mlx5_uars_page`, CQ/WQ structs).
- Integration role: lets the rest of HWS queue work, test fullness/emptiness, generate deferred completions, and choose HW SQ posting versus FW generation.
- Risks: several helpers are purely arithmetic (`empty/full/inc_rule/dec_rule/gen_comp`) and assume callers serialize access and prevent completion ring overflow; `used_entries` counts logical rules, not raw WQEBBs.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/table.c`
- Purpose: creates/destroys HWS tables, their default firmware flow tables, and the “default miss” chaining between tables.
- Important symbols: `mlx5hws_table_create_default_ft()` allocates the anchor FT and, for FDB, connects it to a shared default-miss table; `mlx5hws_table_connect_to_miss_table()` rewires miss handling either to another table’s FT or matcher RTCs; `mlx5hws_table_set_default_miss()` maintains the reverse-link list.
- Dependencies: command layer functions for FT create/modify/destroy, default STC acquisition, matcher lists, and `ctx->ctrl_lock`.
- Integration role: this is the structural control-plane object above matchers; matchers hang off `tbl->matchers_list`, and miss routing is updated as matchers/tables come and go.
- Risks: support is effectively limited by `mlx5hws_table_get_fw_ft_type()` to FDB tables in this subset; miss-table rewiring depends on capability `ignore_flow_level_rtc_valid`; list membership for `default_miss.next/head` must stay consistent or destroy paths reject the table.
- Study notes: the connection model is “last FT of source table” -> either destination FT or destination first matcher RTC; when matchers exist, miss action and RTC are programmed separately.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/table.h`
- Purpose: declares the HWS table object and helper APIs.
- Important symbols: `mlx5hws_default_miss` stores both outbound miss target and inbound sources; `mlx5hws_table` holds FT id/type/level/uid plus matcher/default-miss linkage.
- Configuration helpers: `mlx5hws_table_get_fw_ft_type()` only maps `MLX5HWS_TABLE_TYPE_FDB` to `FS_FT_FDB`; `mlx5hws_table_get_res_fw_ft_type()` selects RX/TX resource FT type for FDB.
- Integration role: shared by table, matcher, and miss-routing code.
- Risks: inline helpers make non-FDB support an explicit `-EOPNOTSUPP`; callers must not assume broader table-type coverage.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/vport.c`
- Purpose: caches GVMI lookups for HWS vports.
- Important symbols: `mlx5hws_vport_init_vports()` initializes the xarray and preloads eswitch-manager/uplink identities; `mlx5hws_vport_get_gvmi()` returns cached or dynamically queried GVMI; `hws_vport_add_gvmi()` inserts newly queried entries.
- Dependencies: eswitch-manager capability, `mlx5hws_cmd_query_gvmi()`, xarray APIs.
- Integration role: provides per-vport VHCA identity needed when steering to vports or programming per-vport resources.
- Risks: only valid for eswitch-manager contexts; dynamic insertion retries on `-EBUSY` via a reload loop but otherwise returns generic `-EINVAL` on query failure.
- Study notes: manager and uplink are special-cased and never stored in the xarray.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/vport.h`
- Purpose: minimal public interface for HWS vport/GVMI management.
- Important symbols: init/uninit plus `mlx5hws_vport_get_gvmi()`.
- Integration role: thin layer above command queries so other HWS code can stay cache-oriented.
- Risks: no locking policy is documented here; correctness depends on xarray behavior and external context lifetime.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_action.c`
- Purpose: central SWS action engine: validates action sequences, converts high-level actions into STE action attributes, and allocates/destroys all action object types.
- Important symbols/configuration: `next_action_state` is the domain-specific action legality matrix; `mlx5dr_actions_build_ste_arr()` is the main compiler from action list to STE attributes; factory functions create dest-table, range, reformat, modify-header, VLAN, sampler, vport, ASO, and multidestination actions; `mlx5dr_action_destroy()` unwinds per-type resources.
- Dependencies: `dr_ste` encoding helpers, command layer for flow-table/reformat/modify-header objects, arg/definer managers, domain/vport capabilities, FW multidest/checksum-recalc helpers.
- Integration role: sits between rule API and STE builders. Matchers/rules hand it an ordered action list; it enforces hardware sequencing constraints and fills the per-rule action STE payload.
- Risks: legality is encoded in a giant state table, so regressions are easy if a new action type or capability is added incompletely; checksum-recalc/TTL handling has hidden device-specific workarounds; modify-header conversion enforces field-type, ordering, and paired-action hazards; refcount ownership is nontrivial for nested actions like range and multidest.
- Study notes: read `mlx5dr_actions_build_ste_arr()` first, then the create/destroy families. The most ABI-sensitive pieces are the action-state matrix and SW-to-HW modify-header translation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_arg.c`
- Purpose: manages pools of modify-header argument objects used when pattern/argument offload is supported.
- Important symbols: `dr_arg_pool_alloc_objs()` allocates one firmware object covering a range and slices it into software `mlx5dr_arg_obj`s; `mlx5dr_arg_get_obj()` picks a chunk-sized object and programs its contents via `mlx5dr_send_postsend_args()`.
- Dependencies: domain capability bits for argument granularity/max allocation, command create/destroy for header-modify-argument objects, send path for programming data, list+mutex-based free pools.
- Integration role: backing store for modify-header and decap actions that use shared patterns plus per-rule arguments.
- Risks: chunk-size classes are coarse (`<=8/16/32/64` actions); object range math depends on capability logs; failures after allocation must return objects to the pool correctly.
- Study notes: `mlx5dr_arg_get_obj_id()` adds `obj_offset` to the base firmware object id, so the “id” consumed by hardware is a range-relative index, not a standalone object handle.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_buddy.c`
- Purpose: generic buddy allocator used by SWS ICM pools.
- Important symbols: `mlx5dr_buddy_init()` creates one bitmap per order; `mlx5dr_buddy_alloc_mem()` finds/splits blocks; `mlx5dr_buddy_free_mem()` merges with free buddies.
- Dependencies: bitmap helpers, list membership for embedding into higher-level ICM pool structures.
- Integration role: low-level allocator for STE/action/pattern device-memory chunks.
- Risks: correctness depends entirely on consistent order/segment conversions (`seg <<= order` on alloc, `seg >>= order` on free); no internal locking, so callers must serialize.
- Study notes: `num_free[order]` is the fast availability summary; bitmaps store free blocks, not allocations.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_cmd.c`
- Purpose: wraps mlx5 firmware/devx command construction for the SWS stack.
- Important symbols: query helpers (`mlx5dr_cmd_query_*`), flow-table lifecycle (`create/destroy/query`), modify-header/reformat/definer/general-object commands, flow-group/FTE programming, and steering sync.
- Dependencies: mlx5 command macros (`MLX5_SET/GET/ADDR_OF`), core command execution APIs, eswitch/vport helpers.
- Integration role: the only layer here that knows firmware command layouts; higher layers express intent through typed attr structs.
- Risks: this file is ABI-sensitive: field placement, table type semantics, destination encoding, and extended-destination rules must match firmware exactly; several paths silently rely on capability queries done elsewhere.
- Study notes: `mlx5dr_cmd_set_fte()` is the densest routine: it handles destination encoding, packet reformat attachment, counters, VLAN actions, and vport/vhca ownership flags in one buffer layout.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_dbg.c`
- Purpose: exports an FDB steering dump via debugfs by walking domains, tables, matchers, rules, and actions and serializing them into record-oriented text.
- Important symbols: dump record enums (`DR_DUMP_REC_TYPE_*`), buffered dump staging via `mlx5dr_dbg_dump_data_*`, object registration hooks (`mlx5dr_dbg_tbl_add/del`, `mlx5dr_dbg_rule_add/del`), and seq_file ops (`dr_dump_*`).
- Dependencies: debugfs, seq_file, kernel hex helpers, domain/table/matcher/rule/action structures, ICM address helpers.
- Integration role: diagnostic visibility layer for the SWS steering graph and its compiled STE/action state.
- Risks: dump generation can be large and memory-heavy (`64 MiB` buffers chained as needed); output format is ad hoc and consumers depend on stable record ids/field order; only FDB domains are supported.
- Study notes: `dr_dump_rule_action_mem()` is the best map from in-memory action objects to the debug format; `dr_dump_domain_all()` holds both domain and debug mutexes during traversal.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_dbg.h`
- Purpose: debug-dump constants, storage structs, and registration API declarations.
- Important symbols: `MLX5DR_DEBUG_DUMP_BUFF_SIZE`, `MLX5DR_DEBUG_DUMP_BUFF_LENGTH`, dump-state enum, `mlx5dr_dbg_dump_info`.
- Integration role: shared contract for domain debugfs support.
- Risks: large fixed buffer size means memory pressure is a design assumption, not a dynamic tuning choice.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_definer.c`
- Purpose: caches and refcounts match-definer firmware objects by their exact selector/mask configuration.
- Important symbols: `dr_definer_compare()`, `dr_definer_find_obj()`, `dr_definer_create_obj()`, `mlx5dr_definer_get()/put()`.
- Dependencies: xarray storage in `dmn->definers_xa`, command create/destroy definer, refcounts.
- Integration role: shared resource manager for features like range match that need firmware definers.
- Risks: lookup is linear over the xarray contents, not keyed by the full selector tuple; code rejects definer ids above `0xff` because STE format only stores 8 bits.
- Study notes: the cache key includes `format_id`, DW selectors, byte selectors, and raw `match_mask`; any mismatch creates a new firmware object.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_domain.c`
- Purpose: creates/destroys SWS domains, discovers capabilities, allocates core resources, caches vport caps, and manages peer domains plus checksum-recalc helper tables.
- Important symbols: `mlx5dr_domain_create()/destroy()`, `dr_domain_caps_init()`, `dr_domain_init_resources()`, `mlx5dr_domain_get_vport_cap()`, `mlx5dr_domain_get_recalc_cs_ft_addr()`, `mlx5dr_domain_set_peer()`.
- Dependencies: device capability queries, PD/UAR allocation, ICM pools, send ring, modify-header pattern/arg managers, debug dump init, xarrays for vports/definers/peers/checksum tables.
- Integration role: top-level object for all SWS resources; tables, actions, definers, send ring, and device-memory pools hang off the domain.
- Risks: domain type support is capability-gated and format-version-sensitive; peer-domain refs are manually managed in an xarray; cached vport caps are populated lazily and can race into `-EBUSY` retry logic.
- Study notes: capability initialization separates generic device caps from FDB-specific eswitch/vport caps; resource teardown order mirrors creation and matters because hardware sync happens before destruction.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_fw.c`
- Purpose: builds small firmware-owned flow-table helpers used by SWS, mainly checksum-recalculation tables and multidestination forwarding tables.
- Important symbols: `mlx5dr_fw_create_recalc_cs_ft()` creates a terminating FDB FT with a dummy TTL modify-header action to force checksum recalculation; `mlx5dr_fw_create_md_tbl()` creates a firmware multidest FT and installs one FTE.
- Dependencies: command wrappers for FT/group/FTE/modify-header operations, domain capability data.
- Integration role: device/firmware workaround layer used by action compilation when hardware STE behavior is insufficient.
- Risks: these helpers create real firmware objects that must be torn down in strict reverse order; checksum-recalc FT logic depends on a specific “add zero to TTL” behavior.
- Study notes: `recalc_cs_ft->rx_icm_addr` is cached because action compilation needs the destination ICM address, not just the firmware table id.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_icm_pool.c`
- Purpose: allocates and recycles SW ICM memory for STEs, modify actions, and modify-header patterns using device memory, MKEYs, buddy allocators, and a “hot memory” delayed-free model.
- Important symbols/configuration: `mlx5dr_icm_pool_create()/destroy()`, `mlx5dr_icm_alloc_chunk()/free_chunk()`, per-type hot-memory thresholds, `dr_icm_pool_mr_create()` for DM+MKEY setup, `dr_icm_buddy_create()` for backing allocators, and STE cache preallocation for STE ICM.
- Dependencies: device-memory allocation (`mlx5_dm_sw_icm_alloc`), MKEY creation, buddy allocator, domain chunk/hash-table slab caches, steering sync command.
- Integration role: foundational allocator for all compiled steering memory; higher layers consume `mlx5dr_icm_chunk` objects and derive ICM/rkey/MR addresses from them.
- Risks: frees are deferred into `hot_chunks_arr` until sync threshold triggers, so memory pressure and reuse latency are coupled to hardware synchronization; chunk sizing and address calculations differ by ICM type and must stay aligned with hardware entry sizes.
- Study notes: STE chunks additionally carry parallel software caches (`ste_arr`, `hw_ste_arr`, `miss_list`) so the pool is both a device-memory allocator and a host-side state cache.

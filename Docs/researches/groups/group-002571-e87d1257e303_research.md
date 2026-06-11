## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action.h`
- Purpose: central action-layer definitions for HWS steering. It describes how rule actions are represented in memory, how they map onto STC/WQE slots, and how action templates/setters are applied to generated GTA WQEs.
- Important symbols/configuration: `MLX5HWS_ACTION_MAX_STE` bounds action STEs per rule; `mlx5hws_action_stc_idx` and `mlx5hws_action_offset` define fixed STC/dataword placement; `mlx5hws_action_setter_flag` encodes action packing modes; `mlx5hws_action_template` stores per-stage setter callbacks plus action type array.
- Key structs: `mlx5hws_action` is a tagged union for many action kinds including modify-header, reformat, ASO, vport, destination array, sampler, insert/remove header, and range actions; `mlx5hws_actions_apply_data` carries WQE build state; `mlx5hws_actions_wqe_setter` holds function pointers for composing single/double/triple/hit/counter actions.
- Dependencies/integration: relies on pool chunks, send engine/WQE structs, context common resources, table types, and STC allocation helpers declared elsewhere. The inline setters explicitly consume `common_res->default_stc`.
- Risks: structure is tightly coupled to firmware-defined STC slot ordering and bit packing. `mlx5hws_action_apply_setter()` mutates control word bits directly (`num_of_actions << 29`), so any layout drift would silently corrupt programming. Jumbo vs non-jumbo handling is also hard-coded.
- Study notes: this file is the schema layer for the rest of action code. Follow `mlx5hws_action_template_process()`, STC alloc/free helpers, and default/shared STC lifecycle in implementation files to understand how these descriptors become hardware objects.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action_ste_pool.c`
- Purpose: runtime allocator and garbage collector for action STE tables. It provisions STE pools, binds them to RTCs/STCs, and hands out chunks to rules.
- Important flow: `hws_action_ste_table_alloc()` grows table size geometrically from `INIT_LOG_SZ` toward `MAX_LOG_SZ`, creates a buddy-backed STE pool, two RTCs (RX/TX), and a jump-to-STE-table STC, then links the table into an `available` list.
- Pool topology: one `mlx5hws_action_ste_pool` per queue, with three optimization classes chosen by `hws_action_ste_choose_elem()` for RX+TX, RX-only, or TX-only use. This avoids wasting mirrored STE space for one-sided rules.
- Cleanup path: delayed work `hws_action_ste_pool_cleanup()` scans all queues and optimization buckets, collects stale fully-allocated tables that have been unused longer than `MLX5HWS_ACTION_STE_POOL_EXPIRE_SECONDS`, destroys them, then reschedules itself.
- Dependencies/integration: uses `mlx5hws_pool_*`, `mlx5hws_cmd_rtc_create/destroy`, `mlx5hws_action_alloc_single_stc/free_single_stc`, jiffies/time helpers, delayed work, and the context’s global STC pool/caps.
- Risks: naming and list semantics are subtle: allocation moves a table to `full` when `mlx5hws_pool_empty()` is true, so “full” here means no free STE chunks left. Cleanup only scans `available`, so stale full tables are retained until at least one chunk is freed back. Concurrency is serialized by one mutex per queue pool; the design assumes low contention.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action_ste_pool.h`
- Purpose: public interface and data model for the action STE pool subsystem.
- Important configuration: log-size growth knobs (`INIT_LOG_SZ`, `STEP_LOG_SZ`, `MAX_LOG_SZ`) and cleanup/expiry intervals are defined here, making this header the sizing policy surface for action STE tables.
- Key structs: `mlx5hws_action_ste_table` couples a pool, its RX/TX RTC ids, and a jump STC; `mlx5hws_action_ste_pool_element` groups tables by optimization mode and tracks largest table size seen; `mlx5hws_action_ste_pool` wraps a mutex plus one element per optimization mode; `mlx5hws_action_ste_chunk` is the rule-facing allocation record.
- Dependencies/integration: depends on `mlx5hws_pool`, context, list, mutex, and `mlx5hws_pool_optimize` types from other headers. The comment documents that callers must pre-fill `chunk->ste.order` before allocation.
- Risks: API correctness relies on callers supplying the correct order and later freeing through the returned `action_tbl`; there is no extra validation surface in the header.
- Study notes: read this before `action_ste_pool.c`; it makes the three-level ownership model clear: context queue pool -> optimization bucket -> action STE table -> chunk.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/buddy.c`
- Purpose: simple buddy allocator over bitmap arrays for variable-order segment allocation.
- Core logic: `mlx5hws_buddy_alloc_mem()` finds the smallest free segment at or above the requested order, clears it, recursively splits larger blocks, and returns a segment index shifted by order; `mlx5hws_buddy_free_mem()` merges with free buddies while possible.
- Important symbols: `mlx5hws_buddy_mem` stores one bitmap and free-count per order, with `max_order` defining total managed space.
- Dependencies/integration: uses kernel bitmap helpers, `kcalloc`, `bitmap_zalloc`, `find_first_bit`, and warning macros. It is likely consumed by generic pool code, not directly by steering logic in this prompt.
- Risks: return type for allocation is `int`, with negative errors and non-negative segment indices sharing the same channel; callers must distinguish correctly. No internal locking exists, so synchronization must be external.
- Study notes: this is infrastructure. Understanding its segment numbering (`seg <<= order` on alloc, `seg >>= order` on free) helps when reading pool chunk offsets elsewhere.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/buddy.h`
- Purpose: declaration header for the buddy allocator.
- Important API: `mlx5hws_buddy_create()`, `mlx5hws_buddy_cleanup()`, `mlx5hws_buddy_alloc_mem()`, and `mlx5hws_buddy_free_mem()`.
- Data model: `mlx5hws_buddy_mem` exposes raw bitmap/free-count arrays plus `max_order`, so users of the type can inspect allocator state directly.
- Dependencies/integration: very small surface, intended to be embedded by higher-level pool code.
- Risks: no lifetime wrapper beyond create/cleanup, and no locking contract is encoded here.
- Study notes: pair this with `buddy.c`; there are no policy knobs here beyond `max_order`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc.c`
- Purpose: implementation of the backward-compatible matcher/rule layer (“BWC”), including queue assignment, matcher creation/destruction, action-template extension, resize/rehash, and synchronous rule create/update/delete flows.
- Matcher lifecycle: `mlx5hws_bwc_matcher_create()` decides between simple and complex matchers; `mlx5hws_bwc_matcher_create_simple()` allocates per-BWC-queue rule lists, creates an initial dummy action template, a match template, and an HWS matcher configured for hash-based insertion/distribution and resizing.
- Rule lifecycle: `mlx5hws_bwc_rule_create()` allocates a wrapper, computes skip_rx/skip_tx, chooses a random BWC queue, then inserts via simple or complex path. Delete/update similarly route by matcher type, with synchronous queue polling after HW operations.
- Resize logic: rule counts are tracked separately for RX/TX. Crossing `MLX5HWS_BWC_MATCHER_REHASH_PERCENT_TH` sets `rehash_required`, and insertion/delete paths may temporarily drop one queue lock, acquire all BWC queue locks, and rebuild the matcher via `hws_bwc_matcher_move()`.
- Action-template extension: `hws_bwc_matcher_find_at()` and `hws_bwc_matcher_extend_at()` lazily add matcher ATs based on actual rule action sequences. This lets one matcher host heterogeneous action lists up to `MLX5HWS_MATCHER_MAX_AT`.
- Dependencies/integration: relies heavily on HWS matcher/rule/action-template APIs, send queue polling/flush, context BWC queue locks, atomic counters, and complex-matcher helpers from `bwc_complex.c`.
- Risks: lock choreography is delicate; several paths unlock one queue, lock all queues, then relock the original queue. Rehash errors are only partially recoverable; code explicitly chooses forward progress over rollback. There is also a small logging bug in `mlx5hws_bwc_rule_create_simple()` where AT lookup failure logs `ret` although `at_idx` is the failing value.
- Study notes: this file is the operational core of BWC. Follow `hws_bwc_rule_cnt_inc_with_rehash()`, `hws_bwc_matcher_rehash_size()`, and `mlx5hws_bwc_queue_poll()` first; they explain most runtime behavior.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc.h`
- Purpose: types and API for BWC matchers/rules.
- Important configuration: initial matcher size log, resize step, load threshold percent, polling timeout, AT attach batch size, and maximum action count.
- Key structs: `mlx5hws_bwc_matcher_size` splits RX/TX capacity tracking; `mlx5hws_bwc_matcher` owns underlying HWS matcher/template state plus optional complex data and per-queue rule lists; `mlx5hws_bwc_rule` wraps an HWS rule and links complex subrules.
- Integration helpers: `mlx5hws_bwc_queues()` reserves half of non-control queues for BWC and `mlx5hws_bwc_get_queue_id()` maps a BWC-local queue index into the context’s send-queue array.
- Dependencies: requires context, matcher, rule, action types, atomics, and complex subrule data declarations.
- Risks: queue partitioning logic is encoded inline here; any change to queue layout affects all BWC call sites.
- Study notes: read with `bwc.c`; this header names the public/simple vs complex split and the RX/TX-specific resize accounting.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc_complex.c`
- Purpose: splits oversized match masks across up to four chained submatchers, builds isolated tables for later submatchers, deduplicates identical subrules, and implements complex-rule move/destroy logic.
- Mask splitting: `hws_bwc_matcher_split_mask()` repeatedly extracts maximal single-definer subsets using `hws_get_simple_params()`. It auto-injects `metadata_reg_c_6` matches for all but the first submatcher and avoids ambiguous IPv6 lower-dword splits.
- Submatcher topology: first submatcher lives in the original table; later submatchers live in isolated tables created by `hws_isolated_table_create()`, reached through destination-table actions. Non-final submatchers use a fixed chain action list: set REG_C_6, jump to next table, then last action.
- Shared-subrule optimization: `rules_hash` keyed by computed match tag and `chain_ida` let multiple complex rules share one physical subrule per submatcher. `mlx5hws_bwc_complex_subrule_data` holds refcount, chain id, RTCs, and move bookkeeping.
- Rule creation/destruction: `mlx5hws_bwc_rule_create_complex()` clones user match params into a full `fte_match_param`, programs the first subrule, then programs later subrules while patching C6 with the previous chain id. Destroy decrements shared-subrule refs and skips HW delete for non-last sharers.
- Rehash integration: `mlx5hws_bwc_matcher_complex_move()` moves each unique physical subrule once and reuses the resulting RTC ids for duplicates; `mlx5hws_bwc_matcher_complex_move_first()` additionally updates isolated matchers’ end-FT links before moving rules to avoid loops.
- Dependencies/integration: relies on BWC simple matcher APIs, match-template/definer tag generation, rhashtable, ida, isolated tables, destination-table actions, modify-header action creation, and matcher end-ft update helpers.
- Risks: correctness depends on register C6 chain semantics and tag equality being a sufficient proxy for sharing. The splitting algorithm is greedy, not optimal; comments note it may create extra submatchers by refusing byte-granularity squeezing. Concurrent subrule refcount/hash handling is protected only by per-submatcher `hash_lock`.
- Study notes: this file explains why complex matching exists at all. The best entry points are `hws_match_params_exceeds_definer()`, `hws_bwc_matcher_split_mask()`, and `mlx5hws_bwc_rule_create_complex()`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc_complex.h`
- Purpose: declarations for complex BWC matcher support.
- Important configuration: `MLX5HWS_BWC_COMPLEX_MAX_SUBMATCHERS` caps chained submatchers at 4.
- Key structs: `mlx5hws_bwc_complex_subrule_data` is the dedup/refcount record keyed by match tag; `mlx5hws_bwc_complex_submatcher` groups isolated table, jump action, matcher, tag hash, chain id allocator, and lock; `mlx5hws_bwc_matcher_complex_data` owns the submatcher array plus shared metadata/last actions.
- Integration role: this is the bridge between generic BWC matcher/rule code and the complex implementation file.
- Risks: the hard maximum of four submatchers is a functional limit; overlarge masks fail rather than degrade further.
- Study notes: use it as a field guide when navigating `bwc_complex.c`; the comments are concise and accurate.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/cmd.c`
- Purpose: thin firmware-command layer for HWS objects and related flow-table resources.
- Coverage: creates/modifies/destroys flow tables, flow groups, FTEs, forward tables, RTCs, STCs, STEs, definers, header-modify arguments/patterns, packet reformat contexts, SQ state, generated WQEs, and queried capabilities/GVMI.
- Important translation/packing: `hws_cmd_dest_type_to_ifc_dest_type()` maps software destination enums to IFC values; `hws_cmd_stc_modify_set_stc_param()` serializes the large `mlx5hws_cmd_stc_modify_attr` union into firmware-specific `stc_param` layouts; `mlx5hws_cmd_set_fte()` builds variable-length destination lists with optional extended data.
- Capability discovery: `mlx5hws_cmd_query_caps()` issues multiple `QUERY_HCA_CAP` opmods and populates a large capability struct used by context setup, definer construction, and matcher sizing. It also records FW version and ECPF state.
- Dependencies/integration: heavily tied to MLX5 command macros/structures (`MLX5_SET/GET`, IFC enums, command opcodes) and to higher-level steering code via the attribute structs from `cmd.h`.
- Risks: this file is ABI-sensitive; every field write mirrors firmware layout exactly. Several paths return generic `-EINVAL` on poll/command issues, which can hide more specific causes upstream. `hws_cmd_dest_type_to_ifc_dest_type()` warns and returns zero for unsupported types, so callers must avoid unsupported enum values.
- Study notes: this is the hardware boundary. For behavior questions, first find the corresponding attr struct in `cmd.h`, then the setter here, then its caller in action/matcher/context code.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/cmd.h`
- Purpose: declarations and firmware-facing attribute structs for the command layer.
- Important structs: `mlx5hws_cmd_set_fte_attr` and `mlx5hws_cmd_set_fte_dest` model forwarding entries; `mlx5hws_cmd_rtc_create_attr`, `mlx5hws_cmd_stc_create_attr`, and `mlx5hws_cmd_stc_modify_attr` model HWS objects; `mlx5hws_cmd_query_caps` exposes the firmware capability surface consumed across the subsystem.
- Configuration surface: small constants like `WIRE_PORT`, `ACCESS_KEY_LEN`, and extended-destination flags are centralized here.
- Integration role: this header is the contract between high-level steering code and `cmd.c`. Many other files only need these typed attrs rather than raw MLX5 command formats.
- Risks: several unions are wide and overloaded, especially `mlx5hws_cmd_stc_modify_attr`; callers must fill the right union arm to match `action_type`.
- Study notes: this file is valuable for reverse-mapping what higher layers intend to ask firmware to do.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/context.c`
- Purpose: context bring-up/teardown for HWS steering, including capability checks, PD allocation, caches/pools, send queues, action STE pools, vport state, and debugfs.
- Capability gating: `hws_context_check_hws_supp()` rejects missing WQE-based update, non-eswitch-manager ports, insufficient reparse support, missing 8DW STE format, missing required RTC update modes, or missing SELECT definer support. Success sets `MLX5HWS_CONTEXT_FLAG_HWS_SUPPORT`.
- Initialization order: query caps and init vports happen before HWS setup. HWS setup allocates a private PD, initializes pattern/definer/STC pools, marks BWC support, opens send queues, initializes action STE pools, and sets up table tracking.
- Reparse behavior: `mlx5hws_context_cap_dynamic_reparse()` and `mlx5hws_context_get_reparse_mode()` abstract whether the driver can use per-STC reparse (`NEVER` at RTC level) versus conservative always-reparse.
- Dependencies/integration: consumes `mlx5hws_cmd_query_caps`, vport init/uninit, pool/cache init, send queue open/close, action STE pool init/uninit, and debug dump setup. It owns the global `ctrl_lock` and peer context xarray used by definer source-GVMI logic.
- Risks: flags indicate capability modes, but this file currently always sets `BWC_SUPPORT` and not `NATIVE_SUPPORT`; downstream behavior depends on those flags. Partial-init unwind paths are explicit and must stay in sync with future additions.
- Study notes: this is the subsystem root object. Understanding `mlx5hws_context_open()` clarifies where almost every other resource is owned.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/context.h`
- Purpose: public context structure and flag definitions.
- Key data: `mlx5hws_context` owns device/cap pointers, PD, STC pool, per-queue action STE pools, delayed cleanup work, common shared resources, caches, locks, send queues, BWC queue locks, table list, debug info, peer context map, and vport state.
- Important enums: `mlx5hws_context_flags` separate HWS/private-PD/BWC/native support; `mlx5hws_context_shared_stc_type` enumerates shared STC slots currently used for decap-L3 and double-pop.
- Integration helpers: inline predicates expose BWC/native support checks; prototypes expose reparse-capability helpers.
- Risks: this header exposes a very large mutable struct, so many implementation files are tightly coupled to context layout.
- Study notes: pairing this with `context.c` and `action.h` explains common resource ownership like default/shared STCs and default miss tables.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/debug.c`
- Purpose: debugfs dump generator that serializes context, send queues, STC resources, tables, matchers, match/action templates, definers, and action STE tables into a CSV-like stream.
- Output model: each record begins with a numeric `mlx5hws_debug_res_type`. Helpers like `hws_debug_dump_matcher()`, `hws_debug_dump_table()`, and `hws_debug_dump_context_send_engine()` write flat records suitable for post-processing.
- Key integrations: queries flow-table ICM addresses via `mlx5hws_cmd_flow_table_query()`, prints action types via `mlx5hws_action_type_to_str()`, and walks `ctx->tbl_list` plus `ctx->action_ste_pool`.
- Concurrency: whole dumps take `ctx->ctrl_lock`; action STE pool traversal additionally takes each pool mutex while iterating available tables.
- Risks: output stability depends on record formats and enum values staying aligned with whatever external tooling consumes them. Only `available` action STE tables are dumped, not `full` ones, so visibility is incomplete for saturated pools.
- Study notes: useful for understanding runtime object graphs without reading many internals. The CSV schema is implicit in the print order.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/debug.h`
- Purpose: small interface for the debug dump subsystem.
- Important symbols: `HWS_DEBUG_FORMAT_VERSION`, `HWS_PTR_TO_ID()` pointer compaction helper, `mlx5hws_debug_icm_to_idx()` ICM-address normalization, and resource-type enum values starting at 4000.
- Integration role: shared schema constants for `debug.c` and likely external dump parsers.
- Risks: pointer-to-id truncates to low 32 bits; it is suitable for correlation within a dump, not as a unique stable identifier.
- Study notes: the enum names tell you the intended dump granularity even before reading `debug.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/definer.c`
- Purpose: converts user match templates into hardware definer layouts, field-copy metadata, tag masks, and cached firmware definer objects.
- Conversion pipeline: `hws_definer_conv_match_params_to_hl()` parses enabled match criteria blocks (outer, inner, misc, misc2-5), validates unsupported/reserved fields, records tunnel/transport conflict flags, and produces a “header layout” bitmap plus compressed field-copy (`fc`) array. `mlx5hws_definer_calc_layout()` then finds a match/jumbo selector fit.
- Important mechanics: `HWS_SET32/HWS_GET32` manipulate packed tag fields; many per-field setter functions normalize semantic matches into STE encodings, e.g. VLAN qualifier, L3 type, ICMP synthetic words, source GVMI lookup, and flex-parser fields. `hws_definer_best_hl_fit_recu()` is a recursive selector allocator over full DW, limited DW, and byte selectors.
- Caching/object lifecycle: `mlx5hws_definer_get_obj()` caches firmware definer objects by selectors+mask in an LRU-like list with refcounts; `mlx5hws_definer_free()` returns them via `hws_definer_put_obj()`. `mlx5hws_definer_mt_init()` computes layout and instantiates the concrete definer for a match template.
- Dependencies/integration: uses context caps heavily for flex-parser support and selector capabilities, consumes peer context xarray for source GVMI translation, and calls the command layer to create/destroy definer objects.
- Risks: this file encodes a large amount of protocol-specific ABI knowledge and capability gating. Wrong conflict detection or wrong field mapping yields silently incorrect tags. The recursive fit algorithm is greedy/backtracking over a limited selector space; failures return `-E2BIG` and are upstream-significant for complex matcher splitting.
- Study notes: this is one of the highest-value files in the subset. Read it in three passes: match-field conversion, selector fitting, then cache/object lifecycle.

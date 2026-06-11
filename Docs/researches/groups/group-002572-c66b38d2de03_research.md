## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/definer.h`
- Purpose: declares the HWS “definer” model that maps flow match fields into hardware selector/tag layouts. It sets selector budgets (`DW_SELECTORS*`, `BYTE_SELECTORS*`), enumerates every matchable field in `enum mlx5hws_definer_fname`, and defines definer kinds, criteria bits, and tunnel/protocol match flags.
- Important symbols/config: `struct mlx5hws_definer_fc` is the key field-copy descriptor with source/destination bit offsets, masks, field name, and tag/tag-mask writer callbacks; `struct mlx5hws_definer` stores selector arrays, mask, type, and object ID; cache structs provide refcounted reuse.
- Dependencies/integration: hardware-layout structs (`mlx5_ifc_definer_hl_*`) mirror PRM-visible header layouts and are consumed by matcher/definer code when building match tags and definers; exported APIs (`mlx5hws_definer_mt_init`, `mlx5hws_definer_calc_layout`, `mlx5hws_definer_create_tag`, `mlx5hws_definer_compare`) are the matcher-facing entry points.
- Risks/study notes: this file is ABI-sensitive because many structs encode exact bit widths/order; outer/inner duplicates and tunnel-specific fields make selector pressure important; study `fname` enum + `mlx5hws_definer_fc` first, then the hardware layout structs, then the matcher calls into the definer API.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws.c`
- Purpose: bridges legacy flow-steering commands to the HWS backend for FDB namespaces. It creates/destroys HWS namespaces, flow tables, flow groups, FTEs, shared actions, packet-reformat objects, and modify-header objects, and exposes them through `mlx5_flow_cmds_hws`.
- Important symbols/config: `MLX5HWS_CTX_MAX_NUM_OF_QUEUES`/`MLX5HWS_CTX_QUEUE_SIZE` size the HWS context; `mlx5_fs_init_hws_actions_pool()` builds shared tag/VLAN/drop/decap/remove-header actions plus reformat pools; `mlx5_fs_fte_get_hws_actions()` is the core translator from `fs_fte` actions/destinations into ordered `mlx5hws_rule_action[]`.
- Dependencies/integration: depends on `mlx5hws.h`, `fs_hws.h`, `fs_hws_pools.h`, `fs_core.h`, firmware fallback command ops, and xarray caching. It mixes native HWS tables/matchers/rules with firmware-managed terminal tables via `mlx5_fs_cmd_is_fw_term_table()`.
- Risks/study notes: action order is strict and hardware-defined; only VLAN-specific insert/remove-header cases are supported; `mlx5_cmd_hws_packet_reformat_dealloc()` appears to use the L2-to-L2 pool/type for `MLX5_REFORMAT_TYPE_L2_TO_L3_TUNNEL`, which looks inconsistent with allocation; pool creation via xarray is not obviously serialized, so concurrent first-use paths merit scrutiny.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws.h`
- Purpose: shared state definitions for the filesystem-to-HWS adapter.
- Important symbols/config: `struct mlx5_fs_hws_actions_pool` holds shared actions and cached pool/xarray state; `struct mlx5_fs_hws_context`, `mlx5_fs_hws_table`, `mlx5_fs_hws_action`, `mlx5_fs_hws_rule`, and `mlx5_fs_hws_data` hold per-namespace, per-table, per-action, per-rule, and cached-action state; `mlx5_fs_hws_create_action_ctx` parameterizes lazy action creation.
- Dependencies/integration: included by `fs_hws.c` and `fs_hws_pools.c`; wraps public HWS objects (`mlx5hws_context`, `mlx5hws_table`, `mlx5hws_action`, `mlx5hws_bwc_*`) with mlx5 flow-steering ownership and caching semantics.
- Risks/study notes: `mlx5_fs_hws_action` mixes shared HWS action pointer, per-allocation pool data, and lazily materialized firmware reformat ID under a mutex; CONFIG-off stubs make the backend disappear cleanly, so call sites must tolerate `NULL`/`-EOPNOTSUPP`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws_pools.c`
- Purpose: implements bulk/pool sharing for HWS packet-reformat and modify-header actions, plus counter-to-HWS-action wrappers.
- Important symbols/config: `MLX5_FS_HWS_DEFAULT_BULK_LEN` is 65536 entries per bulk action; `mlx5_fs_hws_pr_pool_init()` and `mlx5_fs_hws_mh_pool_init()` attach generic `fs_pool` machinery to HWS-specific bulk creators/destructors; `mlx5_fc_get_hws_action()` and `mlx5_fc_put_hws_action()` wrap counter-backed cached actions.
- Dependencies/integration: depends on the generic `fs_pool` layer, the root FDB namespace being in HWS mode, and public HWS action constructors (`create_reformat`, `create_insert_header`, `create_modify_header`). Each bulk holds one shared HWS action and many per-entry offsets/data payloads.
- Risks/study notes: bulk destruction refuses to proceed if any entry is still acquired; modify-header pool matching is exact on encoded action words; bulk creation silently fails if the root FDB namespace is absent or not in HMFS mode, so callers rely on higher-layer context setup being correct.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws_pools.h`
- Purpose: declares HWS packet-reformat/modify-header pool data structures and APIs.
- Important symbols/config: VLAN insert-header constants (`MLX5_FS_INSERT_HDR_VLAN_*`), decap header indices, `mlx5_fs_hws_pr`/`mlx5_fs_hws_pr_bulk`, and `mlx5_fs_hws_mh`/`mlx5_fs_hws_mh_bulk` capture per-entry offset/data attached to a shared HWS action.
- Dependencies/integration: shared by `fs_hws.c` and `fs_hws_pools.c`; integrates the generic `mlx5_fs_pool` allocator with HWS action objects and per-allocation payload copies.
- Risks/study notes: ownership is split: the pool owns the shared HWS action, while callers own the copied `data` buffer in each acquired entry and must free it before release.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/internal.h`
- Purpose: umbrella internal header for the HWS implementation.
- Important symbols/config: includes most subsystem headers (`context`, `table`, `action`, `definer`, `matcher`, `rule`, `bwc`, etc.), defines common size constants, `IS_BIT_SET`, logging wrappers (`mlx5hws_err/info/dbg`), and `MLX5HWS_TABLE_TYPE_BASE`.
- Dependencies/integration: nearly every `.c` file in this subset includes it to get subsystem visibility and shared helpers.
- Risks/study notes: `is_mem_zero()` treats zero-length input as a warning-worthy special case; local `align()` is a generic bit-mask align helper, so name collisions with other align helpers are something to watch when reading adjacent code.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/matcher.c`
- Purpose: implements matcher lifecycle, resource sizing, template binding, RTC/STE allocation, table linkage, isolated-matcher handling, collision-table creation, action-template attachment, and resize prechecks.
- Important symbols/config: collision heuristics are driven by `hws_matcher_requires_col_tbl()` and `hws_matcher_rules_to_tbl_depth()`; `hws_matcher_bind_mt()` initializes definers and STE ranges; `hws_matcher_bind_at()` processes action templates and computes required action STE depth; `hws_matcher_connect*()` manages ordered matcher linkage inside a table.
- Dependencies/integration: tightly coupled to `definer.h`, `matcher.h`, table command helpers, pool/STC allocation, and action-template processing. It is the glue between public matcher API in `mlx5hws.h` and the low-level RTC/FT topology seen by `rule.c`.
- Risks/study notes: correctness depends on ordered rewiring of end flow tables and default-miss links under `ctx->ctrl_lock`; isolated matchers have separate connection rules from normal matchers; resize precheck compares definers and action-STE capacity, but not a deep equality of attached action templates.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/matcher.h`
- Purpose: declares matcher sizing constants, matcher state structs, and small helpers.
- Important symbols/config: assured collision sizing constants (`*_ASSURED_*`), `MLX5HWS_MATCHER_MAX_AT`, `struct mlx5hws_match_template`, `struct mlx5hws_matcher_match_ste`, and the main `struct mlx5hws_matcher` with flags, IP-version tracking, collision/resize pointers, and table-list linkage.
- Dependencies/integration: consumed by `matcher.c`, `rule.c`, and other internals; inline helpers surface matcher state such as jumbo, resizable, isolated, and insert-by-index mode.
- Risks/study notes: matcher tracks inferred outer/inner IP version state across rules, so rule admission checks in `rule.c` are stateful rather than purely local.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/mlx5hws.h`
- Purpose: public HWS API and type model for contexts, tables, matchers, rules, actions, and BWC helpers.
- Important symbols/config: enums define table types, action types, action flags, matcher modes, insertion/distribution modes, queue actions, and rule/action payload formats; `mlx5hws_is_supported()` checks the two capability bits required for HWS; APIs expose both asynchronous rule insertion and blocking BWC wrappers.
- Dependencies/integration: this is the main contract used by `fs_hws.c` and backed by the internal matcher/rule/action/table code in this subset.
- Risks/study notes: many actions expose caller-managed offsets into shared resources, and the header explicitly warns those offsets must remain unique; useful reading order is context/table APIs, then matcher/rule APIs, then the action constructors, then the BWC helpers.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pat_arg.c`
- Purpose: manages header-modify pattern caching, argument object sizing/allocation, inline GTA writes, reparse detection, and modify-action normalization.
- Important symbols/config: `mlx5hws_arg_*size*()` map byte/action counts to FW argument chunk sizes; `mlx5hws_pat_require_reparse()` flags modify patterns that can change parse structure; pattern cache APIs (`mlx5hws_pat_get_pattern`/`put_pattern`) memoize FW pattern IDs; `mlx5hws_pat_calc_nop()` inserts NOPs between dependent modify operations.
- Dependencies/integration: depends on PRM action encodings, send-engine WQE helpers, command-layer pattern/arg create/destroy APIs, and `ctx->pattern_cache`. It underpins modify-header and decap/insert/remove action programming.
- Risks/study notes: field-limitation checking is stubbed out to always succeed; cache lookup is a linear list under one mutex; `mlx5hws_pat_calc_nop()` can fail if dependency-induced NOP insertion exceeds `max_actions`, which matters for large modify-header programs.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pat_arg.h`
- Purpose: declarations for the pattern/argument subsystem.
- Important symbols/config: `enum mlx5hws_arg_chunk_size`, fixed widths (`MLX5HWS_MODIFY_ACTION_SIZE`, `MLX5HWS_ARG_DATA_SIZE`), `struct mlx5hws_pattern_cache`, and the exported APIs for validation, pattern caching, argument allocation, and GTA writes.
- Dependencies/integration: shared by pattern/action code through forward references to `mlx5hws_context` and `mlx5hws_send_engine`.
- Risks/study notes: the chunk-size enum values are logarithmic classes, not byte sizes; callers need to keep “number of actions” versus “data size in bytes” straight when using the helper family.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pool.c`
- Purpose: implements low-level STE/STC resource pools with either bitmap or buddy allocation and optional FDB mirror resource allocation.
- Important symbols/config: `hws_pool_create_one_resource()` issues FW STE/STC create commands; `hws_pool_buddy_*` and `hws_pool_bitmap_*` provide two allocator backends; `mlx5hws_pool_create()` chooses backend from `MLX5HWS_POOL_FLAG_BUDDY` and records allocation size, table type, and optimization mode.
- Dependencies/integration: depends on `buddy.h`, command-layer STE/STC create/destroy functions, and table-type mapping helpers. Higher layers use returned base IDs plus db-managed offsets to carve ranges for match/action resources.
- Risks/study notes: bitmap mode only supports order-0 allocations; destroy only logs if the pool is not fully returned; optimization flags can deliberately allocate zero-sized original or mirror ranges for one-sided FDB use.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pool.h`
- Purpose: declares pool/resource/db types and inline helpers.
- Important symbols/config: `mlx5hws_pool_attr` describes pool type, table type, allocator mode, optimization mode, and allocation log size; `struct mlx5hws_pool` stores the backing resource(s), allocator db, lock, and backend function pointers.
- Dependencies/integration: shared by matcher/action/pool code; inline getters expose base IDs for original and mirror resources.
- Risks/study notes: helper naming is counterintuitive: `mlx5hws_pool_empty()` returns `available_elems == 0` and `mlx5hws_pool_full()` returns “all elements available”, so their semantics read inverted relative to common usage.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/prm.h`
- Purpose: local PRM/IFC ABI definitions for HWS object creation and header modification encoding.
- Important symbols/config: action IDs (`MLX5_MODIFICATION_TYPE_*`), modification fields (`enum mlx5_modification_field`), RTC/STC access/update/reparse modes, header anchors, STC parameter unions, object create command structs, and flow-table modification flags.
- Dependencies/integration: this is the bit-layout reference used by command marshalling, pattern/action encoding, matcher RTC creation, and definer layout code.
- Risks/study notes: highly ABI-sensitive; numeric aliases exist for semantically related fields (`MLX5_MODI_OUT_IP_PROTOCOL` and `MLX5_MODI_OUT_IPV6_NEXT_HDR` share one value), which is convenient but easy to misuse when tracing modify-header programs.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/rule.c`
- Purpose: implements asynchronous rule create/update/destroy and resize-move paths by translating match parameters and rule actions into STE WQEs.
- Important symbols/config: `mlx5hws_rule_skip()` derives RX/TX insertion from rule or matcher flow source; `hws_rule_create_hws()` is the main write path that allocates action STEs, applies setters, builds tags, queues dependent WQEs, and saves delete/resize state; `hws_rule_check_*ip_version()` enforces rule/matcher consistency for ethertype versus IP-version matches.
- Dependencies/integration: depends on matcher state, definer tag creation, send-engine/WQE types, action-STE pools, and public rule APIs declared in `mlx5hws.h`. It is the place where matcher templates become actual RTC entries.
- Risks/study notes: `mlx5hws_rule_create()` bounds checks look off by one because `mt_idx == num_of_mt` and `at_idx == num_of_at` would pass the current `>=` test; action-STE allocation uses `!!ste_attr.rtc_0/1` before those fields are populated from the dependency WQE, which looks like a likely skip-RX/skip-TX propagation bug or at least wasted allocation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/rule.h`
- Purpose: declares rule state, saved match tags, resize bookkeeping, and helper APIs.
- Important symbols/config: tag sizes (`MLX5HWS_MATCH_TAG_SZ`, `MLX5HWS_JUMBO_TAG_SZ`), rule status/move enums, `struct mlx5hws_rule_match_tag`, `struct mlx5hws_rule_resize_info`, and `struct mlx5hws_rule` with live RTC IDs, action STE chunks, unioned tag/resize data, and `skip_delete`.
- Dependencies/integration: shared by `rule.c` and related send/resize paths; the saved control/data segments let resize re-emit an already prepared match STE against a destination matcher.
- Risks/study notes: the union between saved delete tag and resize pointer makes lifecycle ordering critical; `skip_delete` means some logical rule removals intentionally avoid deleting the underlying hardware entry because another complex-rule instance still shares the tag.

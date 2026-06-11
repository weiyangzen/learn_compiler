## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_matcher.c`
**Purpose.** Builds matcher layout for mlx5 software steering: it inspects a match mask, chooses which STE builders are needed, allocates start/end hash tables for NIC/FDB matchers, and links matchers into per-table priority chains.

**Important symbols/configuration.** The many `dr_mask_is_*()` helpers classify mask contents by protocol/features. Capability gates such as `dr_matcher_supp_vxlan_gpe()`, `dr_matcher_supp_tnl_geneve()`, `dr_matcher_supp_tnl_gtpu_*()` and ICMP support checks tie matcher construction to `mlx5dr_cmd_caps`. `dr_matcher_set_ste_builders()` is the core path: it copies the matcher mask into a temporary `struct mlx5dr_match_param`, invokes specific `mlx5dr_ste_build_*()` initializers, and then verifies every mask byte was consumed. `mlx5dr_matcher_select_builders()` later picks the precomputed builder array by outer/inner IPv4/IPv6 combination.

**Dependencies.** Relies on `dr_types.h` types, `mlx5dr_ste_build_pre_check()`, the STE builder API from `dr_ste.c`, hash-table allocation/postsend helpers, Linux list/refcount/mutex primitives, and device capability bits/macros.

**Integration role.** This is the matcher “compile” stage between user-visible match criteria and the low-level STE chain used by rule insertion in `dr_rule.c`. It also owns NIC/FDB matcher lifecycle and list connectivity.

**Risks.** Capability-dependent branches are easy to get wrong: a mask may parse as present but be rejected late if the feature bit is absent. Builder order is semantically important because later code assumes `ste_chain_location` matches builder order. The byte-wise “all mask consumed” check is strict and can reject partially handled fields. `dr_matcher_set_all_ste_builders()` ignores per-combination return codes and only checks whether at least one builder set exists.

**Study notes.** Read this together with `mlx5dr_ste_build_ste_arr()` in `dr_ste.c` and rule insertion in `dr_rule.c`; the temporary mask is intentionally mutated to prove field consumption. The outer/inner split and FDB RX source-port optimization are central behavioral details.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ptrn.c`
**Purpose.** Manages a cache of modify-header “patterns” stored in ICM so identical action patterns can be reused instead of reallocated and reposted.

**Important symbols/configuration.** `struct mlx5dr_ptrn_mgr` owns the domain, an ICM pool, an LRU-like list, and `modify_hdr_mutex`. `dr_ptrn_compare_modify_hdr()` compares cached hardware actions; `COPY` actions compare full 64 bits, others compare only the low 32 bits because inline data is later zero-masked. `dr_ptrn_alloc_pattern()` rounds action count up to a power-of-two chunk size and enforces at least `DR_CHUNK_SIZE_8` granularity. `mlx5dr_ptrn_cache_get_pattern()` either finds and refcounts an existing pattern or allocates one, zeros inline payload for `SET`/`ADD`/`INSERT_INLINE`, and posts it to hardware.

**Dependencies.** Depends on `dr_types.h`, `mlx5_ifc_dr_ste_v1.h` action layouts, ICM allocation APIs, `mlx5dr_send_postsend_pattern()`, Linux list/mutex/refcount helpers, and `MLX5_GET/SET`.

**Integration role.** Sits on the modify-header action path as a deduplication/cache layer; it complements the direct modify-header chunk allocation path in `dr_ste.c` when pattern/argument support exists.

**Risks.** Cache correctness depends on subtle compare semantics for action encodings. Posting to hardware occurs while holding the mutex, so hardware send failures or long latencies directly serialize callers. Destroy warns if the cache is not empty, so reference leaks will surface here.

**Study notes.** The key design detail is that cached pattern data is stored in a masked form because later execution ORs arguments into the pattern. That explains why comparison treats `COPY` differently from data-carrying actions.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_rule.c`
**Purpose.** Creates and destroys rules by translating match values plus actions into concrete STE chains, handling hash collisions, table growth/rehash, action STE extension, and per-domain RX/TX/FDB insertion/removal.

**Important symbols/configuration.** `DR_RULE_MAX_STES_OPTIMIZED` enables small on-stack STE arrays when frame limits allow; otherwise rule creation allocates dynamically. `dr_rule_verify()` copies match parameters and enforces `value & ~mask == 0` for each enabled criteria block. `dr_rule_handle_ste_branch()` is the core insertion step: hash, match existing tag, optionally rehash, or append a collision STE. Rehash uses `dr_rule_rehash_*()` helpers to allocate a larger hash table, copy miss lists, rewrite previous pointers, and send updates. `dr_rule_handle_action_stes()` appends extra STEs when actions cannot fit in the matcher STE count.

**Dependencies.** Uses matcher state from `dr_matcher.c`, STE primitives from `dr_ste.c`, action encoders via `mlx5dr_actions_build_ste_arr()`, send-info helpers from `dr_send.c`, Linux list/refcount helpers, and device/domain lock APIs.

**Integration role.** This is the runtime rule insertion/removal engine layered on top of matchers. It is responsible for turning precompiled builder plans into live steering table entries and for keeping matcher/rule refcounts and debug hooks consistent.

**Risks.** Collision/rehash paths are stateful and failure-prone: partial updates must preserve miss chains, next-table pointers, and refcounts. Duplicate-rule detection only triggers at the last STE in the chain, so correctness depends on identical previous-chain traversal. `dr_rule_skip()` has FDB-specific direction logic that can silently suppress one side of RX/TX insertion. Cleanup paths are long and easy to regress.

**Study notes.** Follow the lifecycle in order: verify params, select builder set by IP version, build STE bytes, insert per builder, append action STEs, send updates in reverse or forward order depending on dependency direction. The miss-list model is essential for understanding collisions.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_send.c`
**Purpose.** Provides low-level transport for programming steering ICM and modify-header arguments through an RC QP/CQ send ring, plus a pooled allocator for `mlx5dr_ste_send_info`.

**Important symbols/configuration.** `QUEUE_SIZE`, `SIGNAL_PER_DIV_QUEUE`, `TH_NUMS_TO_DRAIN`, and `DR_SEND_INFO_POOL_SIZE` size the send queue and batching behavior. `struct postsend_info` abstracts two send types: `WRITE_ICM` and `GTA_ARG`. `dr_rdma_segments()` builds WQEs for RDMA write/read or flow-table access opcodes. `dr_postsend_icm_data()` serializes posting under `send_ring->lock`, manages CQ draining, and tracks signaled completions. Public entry points include `mlx5dr_send_postsend_ste()`, `_htbl()`, `_formatted_htbl()`, `_action()`, `_pattern()`, and `_args()`.

**Dependencies.** Tied directly to mlx5 core/IB internals: QP/CQ creation, DMA registration, mkeys, WQE/CQE formats, UAR doorbells, and driver command interfaces. Also used by rule, matcher, STE, and pattern code.

**Integration role.** This is the hardware programming backend for the steering subsystem. Higher layers prepare STE/action bytes; this file gets them into device memory and ensures visibility/ordering.

**Risks.** Hardware error handling is shallow: an errored CQ/QP flips `err_state` and later posts are skipped. Pending-WQE accounting is subtle because `WRITE_ICM` consumes both write and read operations. Memory-copy fallback for large inline payloads depends on ring buffer indexing and MR setup. Many functions assume device-specific queue semantics and exact structure layouts.

**Study notes.** The paired RDMA write + read for `WRITE_ICM` is the synchronization mechanism worth tracing first. Also note the distinction between writing reduced STE data versus full formatted tables.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste.c`
**Purpose.** Supplies STE-generic utilities: hash/index computation, table allocation/free, STE replacement/removal, match-parameter decoding, pre-checks, builder wrappers, and context-version dispatch.

**Important symbols/configuration.** `struct dr_hw_ste_format` models the logical control/tag/mask layout. `mlx5dr_ste_calc_hash_index()` hashes only tag bytes selected by the table byte mask. `mlx5dr_ste_free()` removes an STE from a miss list, handling head-only, head-with-collision, and middle-entry cases differently and posting the required hardware updates. `mlx5dr_ste_build_pre_check()` rejects unsupported partial masks such as partial `source_port`, partial `source_eswitch_owner_vhca_id`, or IP fields without a full protocol discriminator. `mlx5dr_ste_copy_param()` decodes serialized match buffers into structured `mlx5dr_match_param`, optionally clearing consumed bytes. `mlx5dr_ste_build_ste_arr()` runs the selected builder list to produce the final STE byte array.

**Dependencies.** Depends on `dr_ste.h`, CRC32, `dr_types.h`, ICM pool helpers, send helpers, and per-generation `mlx5dr_ste_ctx` implementations (`v0/v1/v2/v3`).

**Integration role.** Central glue layer between high-level matcher/rule logic and hardware-generation-specific builders. Most other files call into this API rather than touching STE format details directly.

**Risks.** Many functions intentionally mutate masks/values to mark consumption; callers must understand that semantics. Free/removal logic mixes software list surgery with immediate hardware posts and refcount changes, so ordering bugs would be severe. Parameter copying from possibly short buffers uses a tail scratch buffer; that prevents overread but makes layout assumptions important.

**Study notes.** Separate the file mentally into three domains: table/STE lifecycle, match buffer decoding, and builder wrappers. The `mlx5dr_ste_ctx` indirection is the main abstraction boundary.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste.h`
**Purpose.** Declares shared STE constants, helper macros, and the `mlx5dr_ste_ctx` vtable that hardware-specific implementations must populate.

**Important symbols/configuration.** Macros such as `DR_STE_SET_TAG`, `DR_STE_SET_ONES`, `DR_STE_SET_TCP_FLAGS`, `DR_STE_SET_MPLS`, and `DR_STE_SET_FLEX_PARSER_FIELD` encode the “consume and write” pattern used throughout builder code. `dr_ste_calc_flex_parser_offset()` maps flex parser IDs to 4-byte tag slots. `struct mlx5dr_ste_ctx` groups builder initializers, STE field getters/setters, action encoders, modify-header allocation hooks, and send-time formatting hooks. Version entry points `mlx5dr_ste_get_ctx_v0/v1/v2/v3()` expose per-format implementations.

**Dependencies.** Includes `dr_types.h`; nearly every steering source file depends on this header for shared contracts. Builder macros depend on `MLX5_SET`-style generated IFC layouts.

**Integration role.** This header defines the stable interface between core steering logic and per-hardware-format STE encoders.

**Risks.** The macros mutate source structs by zeroing consumed fields, so incorrect reuse of input objects can create hard-to-debug behavior. The vtable is broad; missing or inconsistent function population in a version-specific context will break matcher/rule generation indirectly.

**Study notes.** Treat this as the contract document for `dr_ste.c` and `dr_ste_v0.c`. Understanding `mlx5dr_ste_ctx` makes the rest of the subsystem much easier to follow.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v0.c`
**Purpose.** Implements the ConnectX-5 / steering-format-v0 `mlx5dr_ste_ctx`: lookup-type encodings, tag/bitmask builders, action encoders, and modify-header field mappings for that hardware format.

**Important symbols/configuration.** Large enums define v0 lookup types, action types/opcodes, and modify-header hardware fields. `dr_ste_v0_action_modify_field_arr[]` maps software field IDs to hardware modify-header locations and L3/L4 typing constraints. Core builder families include Ethernet L2/L3/L4, MPLS, GRE, tunnel flex-parser fields, ICMP via flex parser, general-purpose metadata, steering registers, source GVMI/QP, and tunnel header fields. Action setters cover RX decap/pop-vlan/tag and TX push-vlan/encap/modify/counter programming. `ste_ctx_v0` wires all of these into the generic `mlx5dr_ste_ctx`.

**Dependencies.** Uses `dr_ste.h`, CRC/types helpers, generated mlx5 IFC field macros, and capability fields passed through `sb->caps` or domain state in `sb->dmn`.

**Integration role.** This is the concrete backend that `mlx5dr_ste_get_ctx_v0()` returns; generic matcher/rule code becomes real hardware encodings only through this file.

**Risks.** Builder functions commonly consume fields by zeroing them, sometimes across both spec and misc structs, so partial or duplicate encoding bugs can silently surface as “unsupported parameters” later. Several builders depend on flex-parser ID placement and parser bank selection, which is hardware-capability-sensitive. Source GVMI/QP handling reaches into peer-domain/vport capability state and can fail for disabled or invalid vports.

**Study notes.** Start from `ste_ctx_v0` at the bottom, then inspect one builder family end-to-end: bit-mask init, tag builder, and lookup-type selection. The action-setting functions are separate from match builders and are equally important for understanding full STE chain encoding.

## `sources/bpf-next/net/sched/cls_flower.c`
Purpose: tc `flower` classifier implementation. It builds rich flow keys from skb metadata and packet dissection, stores masked filters in per-mask hash tables, supports software match, template constraints, netlink encode/decode, and hardware offload/reoffload.

Important symbols/configuration: `fl_flow_key` mirrors many `flow_dissector_key_*` types; `fl_flow_mask` owns a mask key, computed byte range, dissector, filter hash table, and refcount; `cls_fl_filter` stores the concrete key, masked key, actions, class result, offload state, and RCU lifetime. Netlink ABI is driven by `fl_policy` and nested policies for tunnel/MPLS/CFM options. `fl_ct_info_to_flower_map`, `TCA_FLOWER_KEY_*_POLICY_MASK`, and `CONFIG_NF_CONNTRACK*` gates shape conntrack and flag behavior.

Dependencies: heavy use of `flow_dissector`, `rhashtable`, `idr`, RCU/workqueue cleanup, tc action APIs (`tcf_exts_*`), offload callbacks (`tc_setup_cb_*`), and many protocol helpers for VLAN/MPLS/Geneve/VXLAN/ERSPAN/GTP/PFCP/PPP/CFM/IPsec.

Integration role: `fl_classify()` iterates masks, dissects only masked fields, hashes masked keys, then executes bound tc actions. `fl_change()` parses netlink attributes into key/mask pairs, allocates or reuses shared masks, inserts/replaces filters, and synchronizes software state with hardware. Dump paths (`fl_dump*`) reserialize the same ABI. Template helpers let chains advertise mask expectations to drivers.

Risks: complex lifetime rules around mask/filter replacement, RCU lookup, and deferred frees; correctness depends on `fl_mask_update_range()` and exact masked-byte alignment; tunnel option parsing requires key/mask length parity; range-port logic is linear over `mask->filters`; many protocol branches depend on subtle `n_proto` rewriting (VLAN, PPPoE, MPLS) and compile-time conntrack features.

Study notes: start with `fl_change()`, `fl_set_key()`, `fl_init_dissector()`, and `fl_classify()` as the core data path. Then trace offload via `fl_hw_replace_filter()`/`fl_reoffload()`. For ABI work, inspect `fl_policy`, `fl_set_enc_opt()`, and `fl_dump_key()` together.

## `sources/bpf-next/net/sched/cls_fw.c`
Purpose: simple tc classifier mapping `skb->mark` (fwmark) to class/action entries, with a legacy fallback mode that classifies directly from the mark when no hash table exists.

Important symbols/configuration: `fw_head` holds a global mask and 256-bucket hash table; `fw_filter` stores `id`, optional input ifindex match, class result, actions, and RCU work. `fw_hash()` folds mark bits into `HTSIZE`. `fw_policy` exposes classid, indev, and mask.

Dependencies: tc action framework (`tcf_exts_*`), tc filter/class binding, rtnl/RCU pointer access, and netlink parsing. No hardware offload hooks here.

Integration role: `fw_classify()` masks `skb->mark`, walks the bucket, optionally checks ingress device, then executes actions. `fw_change()` either updates legacy mode, creates the hash head lazily, or replaces/inserts filters. `fw_dump()` exposes current mask, classid, indev, and actions.

Risks: one mask per classifier instance is enforced globally and update attempts with a mismatched mask fail; replacement uses list surgery under RTNL but no per-filter refcounting; legacy mode is intentionally incompatible with shared blocks.

Study notes: understand the two modes first: hash-table mode (`tp->root != NULL`) versus old direct-mark mode (`tp->root == NULL`). The key behavior is concentrated in `fw_classify()`, `fw_set_parms()`, and `fw_change()`.

## `sources/bpf-next/net/sched/cls_matchall.c`
Purpose: tc `matchall` classifier that matches every packet once and applies one class/action program, with optional hardware offload and per-CPU hit counters.

Important symbols/configuration: `cls_mall_head` is effectively the single filter object: actions, result, handle, flags, hardware count, per-CPU `tc_matchall_pcnt`, and delete state. `mall_policy` allows `CLASSID` and `FLAGS`.

Dependencies: tc action APIs, per-CPU allocation, offload callbacks via `TC_SETUP_CLSMATCHALL`, RCU work for deferred destruction, and standard tc binding helpers.

Integration role: `mall_classify()` always matches unless `skip_sw` is set, increments per-CPU hits, and executes actions. `mall_change()` only allows one instance per proto, validates flags/actions, optionally binds a class, and pushes it to hardware. `mall_reoffload()` and `mall_stats_hw_filter()` keep hardware state and stats synchronized.

Risks: singleton design means `mall_change()` returns `-EEXIST` once installed; deletion only marks `deleting` and relies on destroy path later; software behavior is bypassed entirely when `TCA_CLS_FLAGS_SKIP_SW` is set and offload does not succeed.

Study notes: read `mall_change()` and `mall_replace_hw_filter()` together to understand the software/offload contract. `mall_dump()` shows how packet counters and hw stats are merged for user space.

## `sources/bpf-next/net/sched/cls_route.c`
Purpose: `route4` classifier matching route realm/classid information and optionally input interface, organized as per-destination buckets plus a small fast cache.

Important symbols/configuration: `route4_head` owns `fastmap[16]` and `table[257]`; `route4_bucket` has 33 chains for FROM, IIF, and wildcard cases; `route4_filter` carries route key fields, actions, result, and owning bucket. Handle encoding is central: `to_hash()`, `from_hash()`, and `route4_hash_*()` split the 32-bit handle into destination and source/interface selectors.

Dependencies: routing metadata (`skb_dst`, `dst->tclassid`, `inet_iif`), tc actions, RCU + RTNL, and custom fastmap locking.

Integration role: `route4_classify()` checks fastmap first, then searches exact FROM, exact IIF, and wildcard chains, caching non-action outcomes. `route4_change()` constructs handles from netlink `TO`, `FROM`, and `IIF`, creates buckets lazily, and maintains sorted chains. `route4_dump()` reconstructs the ABI fields from encoded handles.

Risks: fastmap uses a global spinlock and coarse invalidation on update/delete; handle construction rules are subtle and easy to misuse; `FROM` and `IIF` are mutually exclusive; caching is disabled when actions return retry/continue semantics.

Study notes: decode the handle format before reading the rest. The matching model becomes clearer once `route4_classify()`, `route4_set_parms()`, and `route4_dump()` are viewed as inverse operations.

## `sources/bpf-next/net/sched/cls_u32.c`
Purpose: universal `u32` classifier implementing programmable multi-level hash tables of key nodes, with optional mark matching, performance counters, class binding, and hardware offload of both hash nodes and key nodes.

Important symbols/configuration: `tc_u_hnode` is a hash table with `divisor`, per-table handle space, refcount, and bucket array; `tc_u_knode` is a rule node containing selector `tc_u32_sel`, next/down links, actions, flags, and optional perf/mark state; `tc_u_common` shares non-root tables across classifiers bound to the same block/qdisc. Feature switches: `CONFIG_CLS_U32_PERF` adds counters, `CONFIG_CLS_U32_MARK` adds mark prefiltering.

Dependencies: tc core, IDRs for handle allocation, RCU + RTNL lifetime management, per-CPU stats, skb header access helpers, and `TC_SETUP_CLSU32` offload callbacks.

Integration role: `u32_classify()` walks hash tables depth-first with a local stack, evaluates `tc_u32_key` selectors, supports variable offsets and linked tables, and executes actions on terminal nodes. `u32_change()` creates hash tables (`TCA_U32_DIVISOR`), creates/replaces key nodes, validates selector blobs, and syncs to hardware. Shared state is initialized in `u32_init()` via `tc_u_common_find()`.

Risks: this file is handle-encoding- and lifetime-heavy. Replacements intentionally share perf/stat pointers until RCU cleanup; linked hash tables use explicit refcounts; malformed selector sizes or bad link handles are rejected but still easy to reason about incorrectly. Classification has explicit dead-loop protection with `TC_U32_MAXDEPTH`.

Study notes: start from the data path in `u32_classify()`, then understand handle spaces (`TC_U32_HTID`, `TC_U32_HASH`, `TC_U32_NODE`) and creation paths in `u32_change()`. The offload split between hnodes and knodes is important for ABI/hardware work.

## `sources/bpf-next/net/sched/em_canid.c`
Purpose: ematch module for matching CAN frame identifiers against a set of `struct can_filter` rules.

Important symbols/configuration: `canid_match` stores a bitmap for all 11-bit standard frame IDs plus a packed copy of raw rules for dump and extended-frame matching. `EM_CAN_RULES_MAX` caps configuration size at 500 filters.

Dependencies: CAN core types (`can_frame`, `can_filter`, `CAN_EFF_FLAG`, `CAN_SFF_MASK`), skb linearization via `pskb_may_pull()`, and ematch registration API.

Integration role: `em_canid_change()` validates the raw rules array, partitions EFF rules first and SFF rules second, and precomputes the SFF bitmap via `em_canid_sff_match_add()`. `em_canid_match()` does direct bitmap lookup for SFF frames and linear rule scan for EFF frames. `em_canid_dump()` returns the original rule set layout to user space.

Risks: SFF matching may expand wildcard-like masks into a full 2048-bit bitmap update loop; EFF frames always use linear search; mixed SFF/EFF semantics depend on `CAN_EFF_FLAG` and do not unify equivalent numeric IDs across frame types.

Study notes: the optimization is the main design point: precompute SFF membership, keep EFF raw. The two-copy pass in `em_canid_change()` is worth noting because it shapes both performance and dump behavior.

## `sources/bpf-next/net/sched/em_cmp.c`
Purpose: minimal ematch for comparing one 8/16/32-bit field from packet data against a constant using `EQ/LT/GT`.

Important symbols/configuration: `tcf_em_cmp` carries layer, offset, alignment, transform flag, mask, operand, and value. `cmp_needs_transformation()` controls endian conversion for 16/32-bit values.

Dependencies: generic tc packet pointer helpers (`tcf_get_base_ptr`, `tcf_valid_offset`), unaligned big-endian accessors, and ematch core.

Integration role: `em_cmp_match()` fetches one scalar at the requested layer/offset, optionally endian-transforms, masks it, and applies the selected comparison operator. Registration uses fixed `datalen = sizeof(struct tcf_em_cmp)`.

Risks: semantics depend on userspace specifying `TCF_EM_CMP_TRANS` correctly; unsupported `align` values fail closed; only fixed-width scalar compares are supported.

Study notes: this is one of the simplest ematches and is a good reference for “fixed datalen, no custom change/dump” registration style.

## `sources/bpf-next/net/sched/em_ipset.c`
Purpose: ematch that delegates membership checks to netfilter ipset.

Important symbols/configuration: configuration payload is `struct xt_set_info`; `em_ipset_change()` resolves and pins the referenced ipset via `ip_set_nfnl_get_byindex()`, while `destroy()` releases it with `ip_set_nfnl_put()`.

Dependencies: ipset API, IPv4/IPv6 header presence checks, `xt_action_param`, `nf_hook_state`, and skb network-offset manipulation.

Integration role: `em_ipset_match()` derives L3 family from packet protocol, prepares `ip_set_adt_opt` and hook state, temporarily pulls skb to network-header-relative layout, then calls `ip_set_test()` with input/output device context.

Risks: only packets with IPv4 or IPv6 protocol are tested; correctness depends on temporary `skb_pull()/skb_push()` pairing; configuration is by ipset index, so userspace must manage ipset lifecycle consistently.

Study notes: the notable part is resource pinning during `change()` and the way matching reuses netfilter/ipset APIs rather than implementing its own parsing logic.

## `sources/bpf-next/net/sched/em_ipt.c`
Purpose: ematch wrapper for selected xtables/iptables matches, letting tc reuse existing netfilter match modules.

Important symbols/configuration: `em_ipt_match` stores the selected `xt_match`, hook, nfproto, and aligned match blob. Policy requires name, hook, nfproto, and match data. Only explicitly whitelisted matches are supported here via `em_ipt_xt_matches` (`policy`, `addrtype`) plus revision-specific validators.

Dependencies: x_tables match lookup and lifecycle (`xt_request_find_match`, `xt_check_match`, module refs, optional match destructor), nf hook state setup, IPv4/IPv6 header validation, and ematch core.

Integration role: `em_ipt_change()` parses nested netlink attrs, validates supported match/revision combinations, loads the xt match module, copies match info, and runs `xt_check_match()`. `em_ipt_match()` then constructs `nf_hook_state` and calls the xt match’s `match()` callback directly. `dump()` exports the selected xt match ABI back to user space.

Risks: support is intentionally narrow; invalid hook/revision combinations are rejected in match-specific validators; match modules own extra cleanup semantics via optional `destroy()`. Runtime behavior depends on the chosen xt match’s family and expectations.

Study notes: this file is mostly a compatibility bridge. The important flow is `get_xt_match()` -> `check_match()` -> runtime `im->match->match()`.

## `sources/bpf-next/net/sched/em_meta.c`
Purpose: generic metadata ematch framework comparing two typed metadata operands, where either side can be a live kernel-derived value or a literal.

Important symbols/configuration: `meta_value` combines `tcf_meta_val` descriptor with stored literal/mask data; `meta_obj` is the runtime collected value/length pair; `meta_match` holds left/right operands. `__meta_ops` maps `(type,id)` to collectors, while `__meta_type_ops` defines per-type compare/change/dump/extra-transform behavior for `INT` and `VAR`.

Dependencies: broad kernel metadata access: skb fields, route info, VLAN tags, socket fields, device lookup, loadavg/random, plus tc/ematch APIs. Some collectors depend on packet locality or optional routing config.

Integration role: `em_meta_change()` parses `tcf_meta_hdr`, validates type/id compatibility, instantiates `meta_match`, and loads literal payloads when present. `em_meta_match()` calls `meta_get()` on both sides, applies any shift/mask extras, then compares according to the left operand’s configured operator. `dump()` reconstructs the header and stored literal data.

Risks: collector availability is uneven and many paths fail if the packet lacks a socket, route, or device context; integer and variable types have different extra-transform semantics; support is table-driven, so unsupported IDs return `-EOPNOTSUPP` at configuration time.

Study notes: read the header comment closely; it explains the model better than the code alone. For implementation, focus on `meta_get()`, `__meta_ops`, and `__meta_type_ops`.

## `sources/bpf-next/net/sched/em_nbyte.c`
Purpose: ematch for exact byte-pattern comparison over an arbitrary packet region.

Important symbols/configuration: `nbyte_data` stores `tcf_em_nbyte` header plus an inline pattern blob. `em_nbyte_change()` validates that the payload length covers the advertised pattern.

Dependencies: tc base-pointer and bounds helpers plus simple `memcmp()`.

Integration role: `em_nbyte_match()` resolves the requested packet layer, advances by offset, checks bounds, and compares `hdr.len` bytes against the stored pattern. Configuration is copied verbatim into ematch-private storage.

Risks: exact-match only, no masks or transforms; userspace must provide a coherent length/pattern pair; performance scales linearly with pattern length.

Study notes: this is the byte-string counterpart to `em_cmp.c`: custom `change()` for variable-length private data, simple runtime match logic.

## `sources/bpf-next/net/sched/em_text.c`
Purpose: ematch that searches for text/pattern occurrences inside a bounded skb byte range using the kernel textsearch subsystem.

Important symbols/configuration: `text_match` records layer-relative start/end offsets and a prepared `ts_config`. `em_text_change()` validates range ordering and prepares the textsearch engine with the named algorithm and pattern.

Dependencies: kernel textsearch API (`textsearch_prepare`, `skb_find_text`, `textsearch_destroy`), tc packet layer helpers, and RTNL for the autoload retry path.

Integration role: runtime matching computes absolute `from`/`to` offsets from per-layer bases and asks `skb_find_text()` whether the configured pattern exists in that interval. Dump serializes algorithm name, offsets/layers, and the compiled pattern bytes.

Risks: autoload behavior is unusual: if the algorithm module had to be auto-loaded, `change()` returns `-EAGAIN` after loading so the caller retries; layer/offset ordering must already define a sane search window; runtime cost depends on chosen textsearch algorithm and window size.

Study notes: the retry logic in `em_text_change()` is the non-obvious part. Otherwise this file is a thin wrapper around textsearch.

## `sources/bpf-next/net/sched/em_u32.c`
Purpose: ematch that reuses a single `tc_u32_key` compare against skb data, effectively a lightweight one-key subset of the full `cls_u32` matcher.

Important symbols/configuration: payload is exactly `struct tc_u32_key`; registration uses fixed `datalen`. Matching uses `off`, `offmask`, `mask`, and `val`.

Dependencies: skb network-header pointer, optional `tcf_pkt_info` next-header state, and `tcf_valid_offset()`.

Integration role: `em_u32_match()` starts from the network header or `info->ptr`, applies masked next-header adjustment, advances by `key->off`, bounds-checks, then performs the standard `((data ^ val) & mask) == 0` test.

Risks: it reads a raw `__be32 *` from packet memory after only offset validation, so semantics assume alignment/access is acceptable on supported architectures; matching context changes if a prior ematch/classifier supplies `tcf_pkt_info`.

Study notes: useful as a compact reference for how `tc_u32_key` semantics are consumed outside the full `cls_u32` hash-table machinery.

## `sources/bpf-next/net/sched/ematch.c`
Purpose: core Extended Match API. It registers ematch kinds, validates netlink-encoded ematch trees, owns module references and private data lifecycle, dumps trees back to netlink, and evaluates ematch expressions with container-based control flow.

Important symbols/configuration: global `ematch_ops` list guarded by `ematch_mod_lock`; `tcf_em_register()`/`tcf_em_unregister()` manage kind registration. `tcf_em_tree_validate()` parses `TCA_EMATCH_TREE_HDR` and `TCA_EMATCH_TREE_LIST`. Special kind `TCF_EM_CONTAINER` stores a forward reference into another sequence. Runtime evaluation uses a fixed local stack sized by `CONFIG_NET_EMATCH_STACK`.

Dependencies: generic netlink attribute parsing, module loader/refcounting, tc ematch helper macros (`TCF_EM_REL_VALID`, `tcf_em_is_*`, `tcf_em_early_end`), and individual ematch modules’ `change/destroy/dump/match` callbacks.

Integration role: classifiers call `tcf_em_tree_validate()` during configuration, stash the produced tree, use `__tcf_em_tree_match()` in the fast path, and later call `tcf_em_tree_destroy()`/`tcf_em_tree_dump()` for cleanup and ABI exposure. The file is the contract point all `em_*` modules plug into.

Risks: validation must prevent loops and invalid references; module autoload can force `-EAGAIN` replay after dropping RTNL; stack depth at runtime is bounded and overflow produces a rate-limited warning plus failure.

Study notes: the file’s opening comment explains the tree encoding and control-flow model. The most important functions are `tcf_em_validate()`, `tcf_em_tree_validate()`, `tcf_em_tree_destroy()`, and `__tcf_em_tree_match()`.

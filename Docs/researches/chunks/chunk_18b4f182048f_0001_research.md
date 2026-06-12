# Chunk Research: chunk_18b4f182048f_0001

Source path: `sources/linux/net/netfilter/nf_tables_api.c`
Line range: 1-10478

## Scope

This chunk covers the first major portion of the Linux nftables netlink API implementation. It defines global registries, netlink attribute policies, transaction allocation/staging helpers, object lookup helpers, and most handlers for table, chain, rule, set, set element, stateful object, flowtable, and generation-id messages. The chunk reaches into the beginning of commit-time machinery through rule blob preparation, chain commit switching, object deletion helpers, and the start of transaction-GC support, but the full commit, abort, module-autoload, register/data parsing, net namespace lifecycle, and module init/exit paths continue after line 10478.

## APIs And Entry Points

Primary netlink callbacks registered in `nf_tables_cb[]` include:

- Table operations: `nf_tables_newtable()`, `nf_tables_gettable()`, `nf_tables_deltable()`.
- Chain operations: `nf_tables_newchain()`, `nf_tables_getchain()`, `nf_tables_delchain()`.
- Rule operations: `nf_tables_newrule()`, `nf_tables_getrule()`, `nf_tables_delrule()`.
- Set operations: `nf_tables_newset()`, `nf_tables_getset()`, `nf_tables_delset()`.
- Set element operations: `nf_tables_newsetelem()`, `nf_tables_getsetelem()`, `nf_tables_delsetelem()`.
- Stateful object operations: `nf_tables_newobj()`, `nf_tables_getobj()`, `nf_tables_delobj()`.
- Flowtable operations: `nf_tables_newflowtable()`, `nf_tables_getflowtable()`, `nf_tables_delflowtable()`.
- Generation query: `nf_tables_getgen()`.

Exported registration and integration APIs visible in this chunk include `nft_register_chain_type()`, `nft_unregister_chain_type()`, `nft_register_expr()`, `nft_unregister_expr()`, `nft_register_obj()`, `nft_unregister_obj()`, `nft_obj_notify()`, `nft_register_flowtable_type()`, `nft_unregister_flowtable_type()`, `nft_flowtable_lookup()`, `nf_tables_deactivate_flowtable()`, `nft_hook_find_ops()`, `nft_hook_find_ops_rcu()`, `nf_tables_bind_chain()`, `nf_tables_unbind_chain()`, set element helpers such as `nft_set_elem_init()`, `nft_set_elem_destroy()`, `nf_tables_set_elem_destroy()`, `nft_set_elem_expr_alloc()`, `nft_set_elem_expr_destroy()`, `nft_set_elem_expr_clone()`, and transaction-destruction flush helper `nf_tables_trans_destroy_flush_work()`.

Several helper APIs used by expressions and set/object backends are only declared or referenced here and implemented later in the file, including `nft_validate_register_store()`, `nft_data_init()`, `nft_data_release()`, and `nft_data_dump()`.

## Control Flow

The common request path is netlink policy validation, lookup of the containing table or object, context construction with `nft_ctx_init()`, semantic validation, object allocation or deactivation, then staging of an `nft_trans` item on `nft_pernet(net)->commit_list`. Mutating callbacks are marked `NFNL_CB_BATCH`, so this chunk mostly prepares state for a later batch commit/abort phase rather than making every change final immediately.

Tables are looked up by name or handle with owner checks. `nf_tables_newtable()` creates a table, initializes chain hash/list heads, assigns a handle, queues `NFT_MSG_NEWTABLE`, and links it into the per-net table list. Updates are restricted mostly to dormant/owner flags via `nf_tables_updtable()`. Deletion may flush a named table or all matching tables, recursively staging rule, set, flowtable, object, chain, and table deletion transactions.

Chains can be regular chains or base chains. Base-chain creation parses hook metadata, resolves chain type modules, allocates optional per-cpu counters, initializes hook ops, creates an empty rule blob, queues a transaction, inserts into both the table chain list and chain rhashtable, and finally registers netfilter hooks. Updates support policy/counter replacement, rename, and netdev hook additions. Deletion can either remove selected netdev hooks from a base chain or recursively delete rules then the chain itself.

Rules are created by parsing expression netlink attributes into `nft_expr_info`, allocating one packed `struct nft_rule` with inline expression storage and optional userdata, initializing expressions, optionally building flow-offload state, incrementing the chain use count, staging a transaction, and inserting the rule relative to a handle or transaction-local id. Replacements are modeled as staged delete plus staged new rule. Deletion stages `NFT_MSG_DELRULE`, creates offload delete state if needed, deactivates the rule for the next generation, decrements chain use, and calls expression deactivate callbacks.

Sets are selected through `nft_select_set_ops()` based on flags, descriptor, and implementation estimates. `nf_tables_newset()` validates flags and key/data/object/timeout/concat/expression shape, supports id-based anonymous-set lookup in the current transaction, initializes the backend, allocates optional set-level expressions, queues a set transaction, and links the set to the table. Existing named sets can be checked for shape equality and queued as update transactions for timeout/gc/size metadata. Deletion rejects busy sets and stages deactivation/destruction.

Set element creation is the most stateful path in this chunk. `nft_add_set_elem()` parses element flags, key/key_end, map data, object refs, timeout/expiration, userdata, and per-element or cloned set expressions. It validates verdict data against all map bindings, constructs an extension template, initializes private element memory, enforces max set size for non-catchall elements, allocates a transaction, inserts through backend or catchall logic, handles duplicate/update semantics for timeouts, and queues a collapsed element transaction when possible. Deletion parses a lookup element, deactivates backend or catchall entry, drops data/object references, and queues `NFT_MSG_DELSETELEM`. Flush uses backend walks plus catchall traversal.

Stateful objects use a global name rhashtable keyed by table pointer plus object name. New object handling resolves a type module, initializes backend-private object state, assigns a handle/name/userdata, queues a transaction, inserts into `nft_objname_ht`, and links into the table. Existing objects may be updated if the object ops provide `update`. Dump/get/reset paths call object `dump` callbacks and audit reset events.

Flowtables register flowtable types globally and manage netdev ingress hook sets. Creation resolves the per-family flowtable type, initializes `nf_flowtable`, parses hook devices, queues a transaction, registers flowtable hooks through backend `setup(FLOW_BLOCK_BIND)` plus `nf_register_net_hook()`, then links the flowtable. Updates add hooks and enforce immutable HW offload flag. Deletion can remove selected hooks or the whole flowtable. The netdevice notifier handles register/unregister/changename events under the nft commit mutex to dynamically add/remove matching hook ops.

Near the chunk end, `nf_tables_validate()` performs deferred whole-table validation for tables marked `NFT_VALIDATE_NEED`/`DO`. Commit-preparation code builds next-generation packed rule blobs per changed chain, and `nf_tables_commit_chain()` swaps generation-specific blobs with RCU freeing of old blobs. Full commit iteration starts after this chunk.

## State And Data Structures

Global state includes expression, object-type, flowtable-type, and GC lists, two spinlocks for destroy/GC lists, global chain type slots indexed by family/type, the object-name rhashtable, and `nf_tables_net_id`. Per-net nftables state is reached through `nft_pernet(net)` and includes table lists, commit lists, binding lists, notify lists, module request lists, destroy work, and validation state.

Core lifetime state uses nftables generation masks. Mutating paths generally call `nft_activate_next()`, `nft_deactivate_next()`, `nft_is_active_next()`, and `nft_active_genmask()` so lookups and dumps can see current or next-generation views consistently. Rules also maintain packed datapath blobs `blob_gen_0`, `blob_gen_1`, and `blob_next` for RCU-safe rule traversal.

Reference counts and use counts protect object lifetimes: tables count chains/sets/objects/flowtables, chains count rules and verdict references, sets count bindings and elements, objects and flowtables count users, and module refs are taken for expression/object/chain/flowtable types. Anonymous sets/chains have special binding transactions so later commit or abort can decide whether to keep or destroy them.

Netdev hook state is represented by `struct nft_hook` containing an interface name or prefix plus an ops list. Base chains and flowtables own hook lists, while hook add/remove updates use temporary `nft_trans_hook` lists. Hook destruction is RCU-deferred when hook lists are visible to packet path readers.

Set element state is extension-template based. Optional extensions include key, key_end, data, expressions, object reference, flags, timeout, and userdata. Catchall elements are held on a separate `catchall_list`; ordinary elements are owned by backend set ops.

## Dependencies

This chunk depends heavily on Linux kernel netlink, nfnetlink, netfilter hook, RCU, rhashtable, module, per-net, audit, flowtable, and netdevice notifier facilities. It includes public nftables headers from `linux/netfilter/nf_tables.h` and private core/offload headers from `net/netfilter/`.

Backend dependencies are supplied through operation tables:

- `struct nft_expr_type` and `struct nft_expr_ops` for expression parse/init/dump/validate/activate/deactivate/clone/destroy behavior.
- `struct nft_set_ops` and built-in set type instances such as hash, rhashtable, bitmap, rbtree, and pipapo variants.
- `struct nft_object_type` and `struct nft_object_ops` for stateful object init/dump/update/destroy.
- `struct nft_chain_type` for base-chain hook functions and type validation.
- `struct nf_flowtable_type` for flowtable init/free/setup/hook behavior.

Optional module autoload is initiated through `nft_request_module()` with names like `nft-chain-*`, `nft-expr-*`, `nft-obj-*`, and `nf-flowtable-*`. The actual module autoload drain and cleanup paths continue after this chunk.

## Risks And Edge Cases

Transaction staging creates many split lifetimes: an object can be linked into visible lists but not yet committed, or deactivated from the next generation but still visible to current readers. Correctness depends on later commit/abort paths preserving use counts, generation masks, RCU grace periods, notification order, and module references.

Netdev hooks are especially race-prone. Chain and flowtable creation register hooks last to avoid packet traversal before structures are fully initialized; unregister/free paths defer hook memory with RCU. Update paths must reject duplicate hooks both in live hook lists and already-staged transactions. Table dormant updates intentionally block hook games in one transaction.

Rule validation is deferred and recursive. Expressions and set verdicts can cause jump/goto validation, with depth bounded by `NFT_JUMP_STACK_SIZE` and per-chain validation state tracking hook/type/depth. Invalid interaction with deferred validation could admit loops or wrong base-chain jumps if expression validate callbacks do not follow the expected contract.

Set element paths have multiple subtle cases: interval end markers cannot carry payload, catchall elements bypass backend insert/remove, duplicate elements can become timeout updates, set maximum size accounts for deactivated elements and backend adjustments, and map/object data reference counts are intentionally activated/deactivated at different transaction phases.

Memory sizing is guarded in several places but remains sensitive: rule inline expression size is limited to 12-bit `dlen`, set extension offsets are limited to `U8_MAX`, transaction element collapse is capped by `NFT_MAX_SET_NELEMS`, and packed rule blob construction rejects sizes over `INT_MAX`.

Reset dump operations for rules, set elements, and objects combine read-side dumps with reset/audit behavior. The exact reset side effects depend on backend `dump(..., reset)` implementations outside this chunk.

## Unresolved Cross-Chunk References

The report stops at line 10478, just before the rest of transaction GC and most commit/abort implementation. Later lines must be consulted for `nft_trans_gc_work_done()` body, GC queue APIs, full `nf_tables_commit()`, `nf_tables_abort()`, commit notifications, audit collection, module autoload cleanup, and final release behavior.

Register/data helper definitions are outside this chunk: `nft_parse_register*`, `nft_validate_register_store()`, `nft_data_init()`, `nft_data_release()`, verdict parsing/dumping, and table release on net namespace teardown. These are required to fully verify expression register safety and data reference ownership.

Per-net initialization, netlink subsystem registration, notifier registration, object rhashtable initialization/destruction, and module init/exit are also outside the requested range. They determine how the global lists, rhashtables, work items, and notifiers visible here are created and torn down.

The exact semantics of backend operations referenced in this chunk are distributed across expression modules, set implementations, object implementations, chain type modules, flowtable code, and offload helpers. This chunk shows how they are called and how errors are handled, but not whether each backend honors the API contracts.

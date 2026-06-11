# Research: sources/bpf-next/net/netfilter/nf_tables_api.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/net/netfilter/nf_tables_api.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/net/netfilter/nf_tables_api.c/chunk-693ca4a8077b-00001-of-00002_research.md` |
| 2 | 262144-308514 | `Docs/researches/chunks/sources/bpf-next/net/netfilter/nf_tables_api.c/chunk-693ca4a8077b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-693ca4a8077b-00001-of-00002`

## `sources/bpf-next/net/netfilter/nf_tables_api.c`

**Purpose:** Implements much of the nftables nfnetlink API control plane: table, chain, rule, set, set element, stateful object, flowtable, generation, notification, audit, validation, and transaction preparation logic. This chunk covers request parsing, object lookup/creation/deletion/update, transaction staging, hook registration, dump/get handlers, and early commit support.

**Important symbols/configuration:**
- Global registries: `nf_tables_expressions`, `nf_tables_objects`, `nf_tables_flowtables`, `nft_objname_ht`, per-table `chains_ht`.
- Transaction helpers: `nft_trans_alloc()`, `nft_trans_commit_list_add_tail()`, `nft_trans_try_collapse()`, `nft_commit_release()`.
- Netlink handlers registered in `nf_tables_cb[]` for `NFT_MSG_*` operations.
- Table/chain/rule/set/object/flowtable policies: `nft_table_policy`, `nft_chain_policy`, `nft_rule_policy`, `nft_set_policy`, `nft_obj_policy`, `nft_flowtable_policy`.
- Validation state machine: `NFT_VALIDATE_SKIP`, `NFT_VALIDATE_NEED`, `NFT_VALIDATE_DO`, with `nft_table_validate()` and recursive `nft_chain_validate()`.
- Set implementation selection: `nft_set_types[]`, `nft_select_set_ops()`.
- Netdev hook support: `nft_netdev_hook_alloc()`, `nf_tables_parse_netdev_hooks()`, `nf_tables_register_hook()`, flowtable hook variants.
- Module autoload paths are compiled under `CONFIG_MODULES` via `nft_request_module()`.

**Dependencies:**
- Linux kernel netfilter/nfnetlink/nftables internals: `struct net`, `sk_buff`, `nlattr`, `nfnl_info`, `nf_hook_ops`, RCU lists, rhashtable/rhltable, per-net nft state.
- nftables core helpers/macros from included headers, e.g. `nft_pernet()`, `nft_active_genmask()`, `nft_activate_next()`, `nft_deactivate_next()`, `nft_use_inc()`, `nft_data_init()`, `nft_data_release()`.
- Set backends such as hash, rhash, bitmap, rbtree, pipapo, and optional AVX2 pipapo.
- Flow offload integration via `nf_flowtable_type`, `nft_flow_rule_create()`, and flowtable hook setup/free callbacks.
- Kernel audit through `audit_log_nfcfg()`.

**Integration role:**
- Acts as the central netlink-facing API layer for nftables state changes.
- Converts user netlink attributes into staged transaction objects, then later commit/abort logic can activate, deactivate, notify, or destroy resources.
- Maintains RCU-visible runtime state while batching mutations under `commit_mutex`.
- Bridges nftables logical objects to kernel hook registration for base chains and netdev/flowtable paths.
- Exports registration APIs for expression, object, chain type, flowtable type, hook lookup, and set/chain binding helpers.

**Risks and sharp edges:**
- Heavy reliance on generation masks, RCU, and transaction phase ordering; incorrect activation/deactivation sequencing can create stale references or packet-path races.
- Reference counts (`table->use`, `chain->use`, `set->use`, object use refs, module refs) are manually balanced across success, error, abort, and commit paths.
- Netdev hook updates have duplicate-detection and rollback paths; partial hook registration failures must unregister exactly what succeeded.
- Set element handling is complex: catchall elements, intervals, timeouts, expression cloning, object refs, map verdict validation, and transaction collapsing all interact.
- `nft_trans_collapse_set_elem()` uses `krealloc()` and temporarily removes list nodes; list integrity depends on the documented ordering assumptions.
- Validation is deferred and recursive; verdict-bearing maps and expressions must mark tables with `NFT_VALIDATE_NEED`.
- Several paths use `WARN_ON_ONCE()` as invariant checks, which indicates assumptions that may become bug-prone if surrounding code changes.

**Study notes:**
- Read this chunk as a transaction-oriented API engine: most “new/delete/update” handlers do not immediately finalize state, they enqueue `struct nft_trans` records and adjust next-generation visibility.
- Table, chain, rule, set, object, and flowtable handlers follow a common pattern: lookup/validate attrs, allocate or find object, stage transaction, update use counts, link into RCU-visible lists.
- Dumps use current generation masks and RCU; mutations use next generation and `commit_mutex`.
- Base chains are special because they map nftables chains to packet hooks; netdev base chains may carry multiple per-device hook ops.
- Anonymous sets and binding chains are lifecycle-managed through binding lists and special deactivate/destroy behavior.
- The visible chunk ends during garbage-collection transaction code, so final GC processing and later commit/abort registration details are not visible here.

### Chunk 2: `chunk-693ca4a8077b-00002-of-00002`

## `sources/bpf-next/net/netfilter/nf_tables_api.c`

Partial view of the nf_tables API implementation covering transaction garbage collection, commit/abort paths, netlink subsystem registration, register/data parsing helpers, per-net lifecycle, and module init/exit.

**Purpose**

This chunk implements core nftables control-plane lifecycle logic: committing or aborting batched netlink transactions, coordinating generation changes visible to packet-path readers, garbage-collecting expired set elements, emitting notifications/audit records, and releasing nftables state during net namespace teardown or netlink owner shutdown.

**Important Symbols And Configuration**

- `nft_trans_gc_*`: allocates, queues, drains, and frees GC transactions for set elements.
  - Async GC uses global `nf_tables_gc_list`, `nf_tables_gc_list_lock`, and `trans_gc_work`.
  - Sync GC requires `commit_mutex` via `lockdep_commit_lock_is_held()`.
  - `gc_seq` prevents GC work from racing stale control-plane transactions.
- `nf_tables_commit()`: central transaction commit path.
  - Validates bound anonymous sets/chains.
  - Runs `nf_tables_validate()`.
  - Commits flow-rule offload.
  - Prepares rule generation storage.
  - Publishes new `base_seq` with `smp_store_release()`.
  - Advances `gencursor`.
  - Applies each transaction by `NFT_MSG_*` type.
  - Sends notifications, audit logs, generation notification, and releases committed transactions.
- `__nf_tables_abort()` / `nf_tables_abort()`: reverse-order rollback path for failed/aborted batches.
  - Restores use counts.
  - Reactivates deleted rules/elements/objects where applicable.
  - Destroys newly-created state.
  - Uses `synchronize_rcu()` before final release.
- `nf_tables_valid_genid()`: validates userspace generation ID and locks `commit_mutex` on success.
- `nf_tables_subsys`: netfilter netlink subsystem descriptor wiring callbacks:
  - `.commit = nf_tables_commit`
  - `.abort = nf_tables_abort`
  - `.valid_genid = nf_tables_valid_genid`
- Register/data helpers:
  - `nft_parse_u32_check()`
  - `nft_dump_register()`
  - `nft_parse_register_load()`
  - `nft_parse_register_store()`
  - `nft_data_init()`
  - `nft_data_release()`
  - `nft_data_dump()`
- Verdict handling:
  - `nft_verdict_init()` validates verdict codes, jump/goto chains, chain binding rules, and increments chain use count.
  - `nft_verdict_uninit()` decrements referenced chain use count.
- Namespace lifecycle:
  - `nf_tables_init_net()`
  - `nf_tables_pre_exit_net()`
  - `nf_tables_exit_net()`
  - `nf_tables_exit_batch()`
- Module lifecycle:
  - `nf_tables_module_init()`
  - `nf_tables_module_exit()`

**Dependencies**

This chunk depends heavily on Linux kernel infrastructure:

- Netfilter/nfnetlink: `nfnetlink_subsys_register`, `nfnetlink_send`, `NFNL_SUBSYS_NFTABLES`.
- RCU: `list_del_rcu`, `call_rcu`, `synchronize_rcu`, `rcu_barrier`.
- Kernel workqueues: `schedule_work`, `flush_work`, `cancel_work_sync`.
- Net namespace pernet operations: `register_pernet_subsys`, `struct pernet_operations`.
- Netlink attributes: `nlattr`, `nla_parse_nested_deprecated`, `nla_put_be32`, `nla_put_string`.
- Audit: `audit_log_nfcfg`.
- Kernel list/refcount/mutex/spinlock primitives.
- nftables internal types and helpers visible by name only, such as `nft_ctx`, `nft_trans`, `nft_set`, `nft_chain`, `nft_rule_expr_deactivate`, `nft_flow_rule_destroy`, and many transaction accessor helpers.

**Integration Role**

This code is the transaction boundary between userspace netlink requests and the live nftables packet-processing state. It ensures updates become visible as coherent generations, while old state is removed through RCU-safe paths.

The commit path integrates multiple nftables subsystems: tables, chains, rules, sets, set elements, objects, flowtables, hardware offload, notifications, audit, module autoloading, and set backend commit hooks. The abort path mirrors this by restoring references and visibility state when validation or transaction application fails.

The module registration sequence makes nf_tables available as an nfnetlink subsystem only after pernet state, chain types, core module support, flowtable notifier, object-name hash table, offload support, and netlink notifier are initialized.

**Risks And Sharp Edges**

- Concurrency is central. `commit_mutex`, `gc_seq`, RCU grace periods, and workqueues must stay correctly ordered.
- `gc_seq` uses odd/even transitions as a busy marker. Incorrect sequencing could allow GC to operate on stale or destroyed sets.
- `nf_tables_valid_genid()` intentionally leaves `commit_mutex` locked on success; callers must reach commit or abort to release it.
- Commit has a “cannot fail after this point” boundary after `base_seq` publication. Any added failure path beyond that would risk partially-visible state.
- Transaction handling is type-specific and asymmetric in places. Changes to a `NFT_MSG_*` case need corresponding commit, abort, destroy, notify, and audit behavior.
- Use-count restoration is delicate: `nft_use_inc_restore()` / `nft_use_dec_restore()` calls must match prior speculative changes.
- Register parsing tracks initialized registers through `ctx->reg_inited`; expressions loading from uninitialized registers return `-ENODATA`.
- Verdict initialization increments chain references for `NFT_JUMP` / `NFT_GOTO`; missing release through `nft_data_release()` would leak references.
- Module autoload temporarily drops and reacquires `commit_mutex`, so it is explicitly delayed until after GC sequence updates during abort.

**Study Notes**

- Read `nf_tables_commit()` and `__nf_tables_abort()` side by side. They are the best map of nftables transaction semantics.
- Pay attention to generation mechanics:
  - `base_seq` invalidates dumps and synchronizes lookup readers.
  - `gencursor` selects the active rules generation.
  - `gc_seq` protects set-element GC from racing transaction commits/aborts.
- For set element lifetime, compare:
  - `nft_trans_gc_catchall_async()`
  - `nft_trans_gc_catchall_sync()`
  - `NFT_MSG_NEWSETELEM`
  - `NFT_MSG_DELSETELEM`
- For ABI/netlink behavior, focus on `nft_parse_register`, `nft_dump_register`, `nft_data_init`, `nft_verdict_policy`, and `nft_verdict_dump`.
- The visible `BUILD_BUG_ON()` checks in module init show transaction container structs rely on `struct nft_trans` being at offset zero for casting/layout assumptions.

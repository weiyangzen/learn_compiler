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

# Chunk Research: chunk_4ab213465039_0002

Source path: `sources/linux/net/netfilter/nf_tables_api.c`
Line range: 10479-12266

## Scope

This chunk covers the tail end of nf_tables transaction garbage-collection helpers, the main nf_tables commit and abort paths, exported helpers for chain dependency validation, register parsing, and data/verdict parsing, plus per-network teardown and module init/exit registration. The first line is inside `nft_trans_gc_work_done()`; its signature and some related GC helpers begin in the previous chunk.

## APIs and Entry Points

- `nft_trans_gc_alloc()`, `nft_trans_gc_elem_add()`, `nft_trans_gc_queue_async()`, `nft_trans_gc_queue_async_done()`, `nft_trans_gc_queue_sync()`, `nft_trans_gc_queue_sync_done()`, `nft_trans_gc_catchall_async()`, and `nft_trans_gc_catchall_sync()` manage batched set-element GC transactions for asynchronous workers and synchronous commit-lock-held callers.
- `nf_tables_commit()` is the nfnetlink subsystem commit callback. It validates pending transactions, prepares rule generations, flips the active generation cursor, applies every transaction type, sends notifications, writes audit records, advances GC sequencing, and hands committed transactions to deferred destroy work.
- `nf_tables_abort()` and `__nf_tables_abort()` are the nfnetlink abort path. They unwind pending transactions in reverse order, optionally revalidate, restore references/state, run set abort callbacks, synchronize RCU, free created objects, handle module autoload requests, and release `commit_mutex`.
- `nf_tables_valid_genid()` is the nfnetlink generation-id gate. It locks `commit_mutex`, stamps the pernet timestamp, compares the userspace genid with `nft_base_seq(net)`, and intentionally leaves the mutex held on success for the subsequent commit/abort callback.
- `nf_tables_subsys` registers this file's nfnetlink callbacks: `.commit = nf_tables_commit`, `.abort = nf_tables_abort`, and `.valid_genid = nf_tables_valid_genid`.
- Exported helper APIs in this chunk include `nft_chain_validate_dependency()`, `nft_chain_validate_hooks()`, `nft_parse_u32_check()`, `nft_dump_register()`, `nft_parse_register_load()`, `nft_parse_register_store()`, and `nft_data_init()`.
- `nft_verdict_dump()`, `nft_data_release()`, and `nft_data_dump()` are global helper functions visible in this file chunk, although only some are explicitly exported here.
- `nf_tables_init_net()`, `nf_tables_pre_exit_net()`, `nf_tables_exit_net()`, and `nf_tables_exit_batch()` implement `pernet_operations` for nf_tables per-network state.
- `nf_tables_module_init()` and `nf_tables_module_exit()` are the module init/exit endpoints declared through `module_init()` and `module_exit()`.
- `nft_rcv_nl_event()` is registered as a netlink notifier and releases non-persistent owner tables when the owning netlink port exits.

## Control Flow

- GC work first moves the global `nf_tables_gc_list` into a local list under `nf_tables_gc_list_lock`, then processes each `nft_trans_gc`. `nft_trans_gc_work_done()` locks the pernet `commit_mutex`, rejects stale batches when `gc_seq` no longer matches or the set is dead, otherwise deactivates/removes the queued set elements and defers object destruction through `call_rcu()`.
- Async GC batching uses `nft_trans_gc_space()` as a capacity test. Full batches are queued to the global work item, and a fresh batch is allocated with the caller-provided `gc_seq`. Empty async batches are destroyed immediately.
- Sync GC batching requires `commit_mutex` according to `lockdep_commit_lock_is_held()`. Full or finished batches bypass workqueue scheduling and go straight to `call_rcu()`, because the control-plane commit path already provides serialization.
- Catchall GC scans `set->catchall_list`. The async variant marks expired elements dead and queues their private element pointers. The sync variant uses `nft_net_tstamp()`, deactivates element data, removes catchall list nodes, and queues the element for eventual free.
- `nf_tables_commit()` returns early when `commit_list` is empty, otherwise initializes an `nft_ctx`, checks binding transactions for unbound anonymous sets or bound chains, validates the ruleset, commits flow-rule offload state, allocates per-table audit data, and prepares next-generation rule arrays for rule add/delete transactions.
- After preparation, commit publishes all chain generation arrays, bumps `net->nft.base_seq` with release ordering, begins an odd/even GC sequence window, advances `net->nft.gencursor`, and then walks `commit_list` applying transaction effects by message type.
- Commit transaction handling covers tables, chains, rules, sets, set elements, objects, and flowtables. Common operations include clearing new objects into the active generation, deleting old objects from RCU lists, unregistering hooks, issuing per-object notifications, deactivating expressions or set payloads, destroying hardware-offload flow rules, and placing sets that need backend callbacks onto `set_update_list`.
- Commit finalization runs set backend `commit()` callbacks, sends batched netlink notifications and generation notifications, emits audit records, ends the GC sequence, resets validation state, and calls `nf_tables_commit_release()` to splice transactions to `destroy_list` for asynchronous destroy work before unlocking `commit_mutex`.
- `nf_tables_module_autoload()` temporarily splices `module_list` out of pernet state, unlocks `commit_mutex`, calls `request_module()` for each request, marks requests done, relocks, and splices the list back. This is only reached from the abort path for autoload actions after the GC sequence has been closed.
- `__nf_tables_abort()` optionally validates for `NFNL_ABORT_VALIDATE`, then walks `commit_list` in reverse. It undoes each transaction type: new objects are removed or left for `nf_tables_abort_release()`, deleted objects are restored, refs are restored with `nft_use_inc_restore()` or `nft_use_dec_restore()`, hook registrations are undone, maps are reactivated, and flowtable/netdev hooks are rolled back.
- Abort queues set backend abort callbacks through `set_update_list`, synchronizes RCU after structural list changes, then performs a second reverse pass that removes every transaction from the list and frees or destroys objects created by aborted transactions through `nf_tables_abort_release()`.
- Register parsing converts legacy 128-bit register numbers and newer 32-bit register numbers into the internal 32-bit register index. Loads reject uninitialized registers by checking `ctx->reg_inited`; stores validate type/range and mark written registers with `bitmap_set()`.
- Data parsing uses nested netlink attribute policies. `nft_data_init()` accepts scalar values when `desc->type` is `NFT_DATA_VALUE`, and verdicts only when a non-NULL context is supplied and `desc->type` is `NFT_DATA_VERDICT`.
- Verdict init accepts immediate accept/drop/continue/break/return codes directly. Jump/goto verdicts require a chain name or chain id lookup in the next generation, reject base or bound chains, reject some set-element binding cases, increment the target chain use count, and store the chain pointer. `NF_QUEUE` and unknown verdict codes are rejected.
- Network namespace pre-exit unregisters hooks for non-owner tables. Namespace exit opens a GC sequence window, verifies no pending commit/set transactions, cleans autoload requests, cancels destroy work, destroys all non-owner tables, closes the GC sequence, unlocks, and warns if pernet lists remain populated.
- Module init registers subsystems in strict order: pernet ops, chain filter, core module, netdevice notifier, object-name rhashtable, offload support, netlink notifier, then nfnetlink subsystem last. Failure labels unwind in reverse order. Module exit unregisters nfnetlink first, then notifiers/offload/filter/route/pernet, waits for GC and RCU callbacks, destroys the object-name rhashtable, and exits the core module.

## State and Side Effects

- `nftables_pernet` state is central in this chunk: `tables`, `commit_list`, `destroy_list`, `commit_set_list`, `binding_list`, `module_list`, `notify_list`, `commit_mutex`, `destroy_work`, `gc_seq`, `validate_state`, and `tstamp` are initialized, mutated, or checked here.
- `gc_seq` acts as a control-plane/GC race detector. `nft_gc_seq_begin()` increments it to an odd busy value; `nft_gc_seq_end()` increments again to publish the stable value. Async GC work drops stale batches if the stored sequence no longer matches.
- Commit updates global packet-path visibility through `net->nft.base_seq` and `net->nft.gencursor`. The base sequence update uses `smp_store_release()` and avoids wrapping to zero.
- RCU list operations are pervasive: committed deletes use `list_del_rcu()`, hook updates use `list_splice_rcu()`, GC frees and transaction destruction are deferred with `call_rcu()` or destroy work, and abort/owner teardown use `synchronize_rcu()` before final object destruction.
- Reference counts and use counts are adjusted throughout. Examples include set refs in GC allocation/destruction, table/chain/object/flowtable `use` counters during commit/abort/teardown, and verdict target chain use counts in data init/release.
- Notifications accumulate on `notify_list`; `nft_commit_notify()` coalesces SKBs into batches up to `NLMSG_GOODSIZE` when report flags match, then sends to `NFNLGRP_NFTABLES`.
- Audit state is temporary per commit. `nf_tables_commit_audit_alloc()` builds one `nft_audit_data` per table, `nf_tables_commit_audit_collect()` aggregates operation counts, and `nf_tables_commit_audit_log()` logs and frees all audit records.
- Data/verdict initialization stores live object references in `struct nft_data`, especially jump/goto chain pointers, and callers must later release them through `nft_data_release()`.
- Netlink owner teardown can synchronously destroy tables associated with a dead netlink port. Persistent owner tables are orphaned by clearing `NFT_TABLE_F_OWNER` instead of being destroyed.

## Dependencies

- Relies on nf_tables core structures and helpers defined elsewhere in this source file and nf_tables headers: `struct nft_ctx`, `struct nft_trans`, transaction accessor helpers, `nft_clear()`, `nft_ctx_update()`, object destroy/release helpers, hook registration helpers, set element helpers, flowtable helpers, and validation helpers.
- Depends on Linux list, RCU, workqueue, mutex, spinlock, refcount, bitmap, notifier, pernet, netlink, audit, and module infrastructure.
- Uses nfnetlink callback contracts through `struct nfnetlink_subsystem`, `NFNL_ABORT_*` actions, `NETLINK_CB(skb).portid`, and netlink attribute parsing/dumping helpers.
- Uses netfilter constants and message types such as `NFT_MSG_NEWTABLE`, `NFT_MSG_NEWCHAIN`, `NFT_MSG_NEWSETELEM`, `NFT_DATA_VERDICT`, `NFT_REG32_00`, `NF_ACCEPT`, `NFT_JUMP`, and `NFNL_SUBSYS_NFTABLES`.
- Offload and hook integration depends on helpers outside this chunk, including `nft_flow_rule_offload_commit()`, `nft_flow_rule_destroy()`, `nft_offload_init/exit()`, netdevice notifier state, chain filter/route init, and flowtable hook unregister functions.
- `nft_objname_ht` and `nft_objname_ht_params` are initialized/destroyed here but declared earlier in the file. Their exact lookup semantics are outside this chunk.

## Risks and Maintenance Notes

- `nf_tables_commit()` has a clear point of no failure after publishing `base_seq` and beginning the GC sequence. Any new error path after that point would risk a partially published ruleset and inconsistent cleanup.
- Lock ownership is subtle. `nf_tables_valid_genid()` deliberately returns with `commit_mutex` held on success, and commit/abort paths are responsible for unlocking. `nf_tables_module_autoload()` temporarily drops the mutex and must run only after the GC sequence has been updated.
- GC correctness depends on `gc_seq`, `set->dead`, RCU ordering, and set refcounts. Missing sequence updates around structural teardown could allow async GC to touch stale set elements.
- Commit and abort transaction switch statements must remain symmetric. Adding a new `NFT_MSG_*` transaction type requires coordinated handling in commit, abort, abort release, audit counting if needed, destroy work, and likely earlier transaction construction chunks.
- Several paths destroy hardware offload flow rules both on commit and abort. Changes to offload lifetime must preserve the distinction between software rule lifetime and hardware flow-rule cleanup.
- Register initialization tracking is a validation safety feature. Expressions that load from registers must have prior stores visible through `ctx->reg_inited`; bypassing `nft_parse_register_store()` can produce false `-ENODATA` errors or miss uninitialized-register bugs.
- Verdict data contains chain references. Failure to pair successful jump/goto initialization with `nft_data_release()` leaks chain use counts and can prevent chain/table deletion.
- `nft_commit_notify()` mutates and frees SKBs while batching. It assumes all entries on `notify_list` are well-formed nf_tables notification SKBs and that report-compatible messages can be concatenated safely.
- Namespace and netlink-owner teardown destroy complex object graphs under `commit_mutex` and RCU synchronization. Bound chains are skipped during direct rule release in `__nft_release_table()`, so binding semantics from earlier chunks are required to reason about full lifetime coverage.
- Module init/exit ordering is dependency-sensitive. `nfnetlink_subsys_register()` is explicitly last so userspace cannot reach partially initialized nf_tables state.

## Unresolved Cross-Chunk References

- The signature and preceding context for `nft_trans_gc_work_done()` are just before this line range, along with `nft_trans_gc_setelem_remove()` and `nft_trans_gc_trans_free()` setup.
- The transaction allocation paths, transaction accessor macros, and destroy-work implementation that consume `commit_list` and `destroy_list` are outside this chunk.
- The full definitions of table, chain, rule, set, object, and flowtable create/update/delete transaction setup are in earlier chunks; this chunk shows how those pending transactions are committed or aborted.
- `nf_tables_validate()`, generation-mask helpers, set element activation/deactivation helpers, expression activation/deactivation helpers, and hook registration helpers are referenced but not defined here.
- The exact parser contracts for register/data helpers are shared with expression implementations outside this file; this chunk only shows the common validation and netlink conversion layer.
- The rhashtable object-name lookup state (`nft_objname_ht`) and `nf_tables_cb` callback table are registered here but defined outside this range.

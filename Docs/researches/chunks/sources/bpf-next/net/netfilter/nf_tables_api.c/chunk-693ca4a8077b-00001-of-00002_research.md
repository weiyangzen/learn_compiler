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

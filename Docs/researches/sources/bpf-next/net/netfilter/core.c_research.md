# Research: sources/bpf-next/net/netfilter/core.c

Source group: `group-004103-4efeeab46bdd`
Grouped report: `Docs/researches/groups/group-004103-4efeeab46bdd_research.md`

## `sources/bpf-next/net/netfilter/core.c`
- Purpose: Netfilter core hook registration/execution layer plus per-net namespace initialization and exported glue hooks for conntrack/NAT/defrag integration.
- Important symbols:
  - Hook storage/RCU lifecycle: `struct nf_hook_entries`, `allocate_hook_entries_size()`, `nf_hook_entries_grow()`, `nf_hook_entries_free()`, `__nf_hook_entries_try_shrink()`.
  - Registration API: `nf_register_net_hook()`, `nf_unregister_net_hook()`, bulk variants, and raw insert/delete helpers.
  - Execution path: `nf_hook_slow()` and `nf_hook_slow_list()`.
  - Integration globals: `nfnl_ct_hook`, `nf_ct_hook`, `nf_nat_hook`, `nf_defrag_v4_hook`, `nf_defrag_v6_hook`.
- Dependencies/integration:
  - Uses RCU plus `nf_hook_mutex` to swap hook arrays safely.
  - Special-cases ingress/egress and `NFPROTO_INET` bridging to per-device hook storage.
  - Updates static jump labels via `nf_hooks_needed` for fast-path hook presence checks.
  - Calls into queueing (`nf_queue()`), conntrack attach/destroy helpers, pernet setup, logging init, and optional lwtunnel init.
- Risks/constraints:
  - Hook ordering is priority-based; BPF hook registrations are forced to unique priorities to avoid ambiguous BPF ordering.
  - Unregistration is non-failing by design; removed hooks are first replaced with `dummy_ops`, then compacted later.
  - Mixed IPv4/IPv6 `NFPROTO_INET` registration is partly transactional: IPv6 failure rolls back IPv4 registration.
  - Concurrency correctness depends on RCU, per-device pointer validity, and correct queue/static-key refcounting.
- Study notes: this is the central runtime dispatcher. To understand packet traversal, start with `nf_hook_slow()`. To understand module attach/detach behavior, follow `__nf_register_net_hook()` / `__nf_unregister_net_hook()`.

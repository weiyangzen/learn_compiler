# Research: sources/bpf-next/include/linux/netfilter.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netfilter.h`
Primary netfilter core header defining hook state, hook registration structures, inline dispatch entrypoints, and cross-subsystem extension hooks for NAT/conntrack/defrag.

- Important symbols: `struct nf_hook_state`, `nf_hookfn`, `struct nf_hook_ops`, `struct nf_hook_entries`, `NF_HOOK()`, `NF_HOOK_COND()`, `NF_HOOK_LIST()`, `nf_register_net_hook[s]()`, `nf_register_sockopt()`, `NF_DROP_GETERR()`, and `NF_DROP_REASON()`.
- Configuration surface: main logic is under `CONFIG_NETFILTER`; static jump-label bypass uses `CONFIG_JUMP_LABEL`; family-specific paths depend on bridge/ARP config; conntrack/NAT helpers are conditionally stubbed under `CONFIG_NF_CONNTRACK` and `CONFIG_NF_NAT`.
- Dependencies: depends on `sk_buff`, `net_device`, net namespaces, RCU, static keys, and lower-level `netfilter_defs.h`. It also exposes RCU pointers to NAT/conntrack hook vtables.
- Integration role: packet paths call `nf_hook()`/`NF_HOOK()` to traverse per-netns hook arrays. Higher-level netfilter modules register `nf_hook_ops`; NAT/conntrack modules plug extra behavior through exported hook structs instead of direct linkage.
- Risks: hook traversal is hot-path and RCU-based; incorrect hook ordering, family/hook indexing, or misunderstanding return semantics (`1` means caller must invoke `okfn`) can corrupt packet flow. `NF_DROP_REASON()` encodes error bits into verdict space and frees the skb immediately.
- Study notes: separate two layers mentally: hook registration/storage (`nf_hook_ops`, `nf_hook_entries`) versus packet invocation (`nf_hook`, `nf_hook_slow`). The `!CONFIG_NETFILTER` stubs show the intended no-op contract.

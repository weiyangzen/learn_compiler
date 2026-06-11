# Research: sources/bpf-next/net/netfilter/nfnetlink_hook.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nfnetlink_hook.c`
Read-only nfnetlink dumper for currently registered netfilter hooks. `nfnl_hook_get()` only supports `NLM_F_DUMP`; `nfnl_hook_dump_*()` resolves the hook head for a family/hook/device, iterates `nf_hook_entries`, and emits function/module metadata plus optional chain/BPF/flowtable descriptors depending on `ops->hook_ops_type`. Dependencies are kallsyms, nftables object visibility checks (`nft_is_active()`), BPF link support, and RCU-safe dump startup; risks/study notes: this is introspection only, NETDEV queries require device name, and consistency is tracked by storing the head pointer snapshot in dump context.

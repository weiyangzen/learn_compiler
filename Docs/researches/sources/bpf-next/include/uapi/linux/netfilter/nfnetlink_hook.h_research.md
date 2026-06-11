# Research: sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_hook.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_hook.h`
Purpose: netlink dump interface for registered netfilter hooks. Important symbols: `NFNLA_HOOK_*`, `NFNLA_HOOK_INFO_*`, `NFNLA_CHAIN_*`, `enum nfnl_hook_chaintype`, `NFNLA_HOOK_BPF_ID`. Integration role: exposes hook number/priority/device plus either nft chain metadata or BPF program IDs; risks/study notes: `NFNLA_HOOK_INFO_DESC` payload type changes with `INFO_TYPE`, so decoders must branch correctly.

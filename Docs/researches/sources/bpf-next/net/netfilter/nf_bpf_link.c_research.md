# Research: sources/bpf-next/net/netfilter/nf_bpf_link.c

Source group: `group-004107-542d3fa1039b`
Grouped report: `Docs/researches/groups/group-004107-542d3fa1039b_research.md`

## `sources/bpf-next/net/netfilter/nf_bpf_link.c`
- Purpose: implements `BPF_LINK_TYPE_NETFILTER`, letting a BPF program attach as an `nf_hook_ops` instance and run on packets through `nf_hook_run_bpf`.
- Important symbols/configuration: `struct bpf_nf_link` binds `bpf_link`, `nf_hook_ops`, netns lifetime tracking, and optional IP defrag hook; `bpf_nf_check_pf_and_hooks()` validates `pf`, hook number, priority, and `BPF_F_NETFILTER_IP_DEFRAG`; `bpf_nf_link_attach()` registers the hook and optionally enables protocol-specific defrag.
- Dependencies/integration/risk/study notes: depends on BPF link core, netfilter hook registration, module auto-loading for `nf_defrag_ipv4/ipv6`, and verifier support via `netfilter_verifier_ops`. Risks are lifetime ordering around detach/release, priority constraints relative to conntrack/defrag, and the very narrow BPF context ABI (`struct bpf_nf_ctx` exposes only `skb` and `state` as trusted BTF pointers). Good entry points are attach path, defrag enable/disable, then verifier access control.

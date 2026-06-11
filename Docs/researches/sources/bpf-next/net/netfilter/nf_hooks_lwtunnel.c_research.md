# Research: sources/bpf-next/net/netfilter/nf_hooks_lwtunnel.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_hooks_lwtunnel.c`
- Purpose: manages a sysctl-controlled static branch enabling netfilter hooks for lwtunnel processing.
- Important symbols: `nf_hooks_lwtunnel_get()`, `nf_hooks_lwtunnel_set()`, `nf_hooks_lwtunnel_sysctl_handler()`, `netfilter_lwtunnel_init()/fini()`, `nf_lwtunnel_net_ops`.
- Configuration: sysctl `net/netfilter/nf_hooks_lwtunnel`; once enabled, disabling returns `-EBUSY`.
- Dependencies: `static_branch` infrastructure, per-net sysctl registration, `CONFIG_SYSCTL`.
- Integration role: per-net sysctl plumbing around a global feature flag used elsewhere in netfilter/lwtunnel code.
- Risks: enable is effectively one-way in this implementation; non-init netns allocate private table copies that must be freed on exit.
- Study notes: small control-plane file; behavior is mostly policy around the jump label.

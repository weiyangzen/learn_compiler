# Research: sources/bpf-next/include/net/netfilter/nf_hooks_lwtunnel.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_hooks_lwtunnel.h`
A very small interface header that only exposes `nf_hooks_lwtunnel_sysctl_handler()` when `CONFIG_SYSCTL` is enabled. Its integration role is sysctl plumbing for netfilter/lwtunnel interaction; study it alongside the sysctl table definitions because this file itself contains no policy or storage.

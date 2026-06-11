# Research: sources/bpf-next/include/net/netkit.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netkit.h`
Declares the CONFIG_NETKIT-facing BPF attach/detach/query hooks and `netkit_peer_dev()` indirection, with stubbed `-EINVAL`/`NULL` fallbacks when the feature is disabled. Its integration role is feature gating: callers must be prepared for the entire API to be inert at build time.

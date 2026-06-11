# Research: sources/bpf-next/fs/nfs/netns.h

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/netns.h`
Defines per-network-namespace NFS private state `struct nfs_net`. Important fields cover DNS resolution cache, block layout device pipe/wait state, global client and volume lists, callback port/IDR/data-server cache for NFSv4, per-net RPC stats, procfs handle, and lock primitives. Dependencies are network namespaces, generic netns registration, RPC stats, procfs, and optional NFSv4 pieces. Integration role: shared mutable container for all NFS clients/resources scoped to a `struct net`, accessed with `net_generic(..., nfs_net_id)`. Risks/study notes: callback/client list state is lock-protected and used by trunking/client-ID logic elsewhere; config guards change layout materially.

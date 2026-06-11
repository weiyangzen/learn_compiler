# Research: sources/bpf-next/include/net/netns/xfrm.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/xfrm.h`
The main per-netns XFRM/IPsec storage header, covering state and policy hashes, caches, notifier sockets, sysctls, dst ops, hash-generation seqcounts, config mutexes, and NAT keepalive work. It is heavily concurrency-sensitive and mixes RCU, spinlocks, seqcount+spinlock, mutexes, and workqueues, so extension work needs a clear map of which tables are lookup-hot and which mutations are serialized.

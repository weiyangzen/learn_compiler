# Research: sources/bpf-next/net/netfilter/nf_conntrack_standalone.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_standalone.c`
- Purpose: standalone conntrack module shell: per-net init/exit, procfs dumpers, stats views, sysctl registration, and optional automatic hook enablement.
- Important symbols/config: module param `enable_hooks`; proc helpers `print_tuple()`, `ct_seq_*`, `ct_cpu_seq_*`; `nf_conntrack_count()`. Sysctl tables expose global and per-net controls for table size, logging, accounting, timestamps, and per-protocol timeouts/knobs.
- Dependencies/integration: ties together conntrack core, per-protocol per-net state, procfs, sysctl, and pernet subsystem registration. `enable_hooks` triggers `nf_ct_netns_get(net, NFPROTO_INET)` during per-net init.
- Risks/study notes: proc iteration walks live hash buckets under RCU and may kill GC-eligible entries while dumping. Non-`init_net` namespaces get read-only access to global sysctls such as max/buckets. This file is the operational surface area for userspace observability and tuning.

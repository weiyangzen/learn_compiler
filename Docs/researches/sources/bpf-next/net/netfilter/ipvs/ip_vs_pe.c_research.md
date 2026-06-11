# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_pe.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_pe.c`
Maintains the global registry of IPVS persistence engines (`ip_vs_pe` list), with lookup by name, module autoload (`request_module("ip_vs_pe_%s")`), and register/unregister helpers exported to PE modules. Important symbols are `__ip_vs_pe_getbyname`, `ip_vs_pe_getbyname`, `register_ip_vs_pe`, and `unregister_ip_vs_pe`; synchronization uses a mutex plus RCU list traversal and explicit module refcount pinning. Its integration role is analogous to the scheduler registry but for persistence helpers consumed by connection-template logic elsewhere. Risks are typical module/RCU lifetime edges: callers must drop PE refs correctly, and the lookup path intentionally tolerates races with unload.

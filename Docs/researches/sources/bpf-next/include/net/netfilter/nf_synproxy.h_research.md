# Research: sources/bpf-next/include/net/netfilter/nf_synproxy.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_synproxy.h`
Defines shared SYNPROXY per-net state (`synproxy_net`, per-cpu stats), parsed TCP option state, and the IPv4/IPv6 init/hook/send/receive helpers used to synthesize SYN-ACK cookies and validate ACKs. Integration is split by family and gated by `CONFIG_IPV6`, with stubbed no-op IPv6 init/fini when disabled; the main risks are per-net hook refcount handling and correctly pairing option parsing with cookie generation/validation.

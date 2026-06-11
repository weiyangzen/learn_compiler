# Research: sources/bpf-next/include/net/netfilter/nf_tproxy.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_tproxy.h`
Declares transparent-proxy helpers for socket lookup, TIME_WAIT handling, address selection, and skb socket assignment for IPv4/IPv6. The inline helpers are easy to get wrong: `nf_tproxy_sk_is_transparent()` consumes the socket ref on failure, `nf_tproxy_twsk_deschedule_put()` requires BH disabling, and `nf_tproxy_assign_sock()` transfers ownership into the skb/destructor path.

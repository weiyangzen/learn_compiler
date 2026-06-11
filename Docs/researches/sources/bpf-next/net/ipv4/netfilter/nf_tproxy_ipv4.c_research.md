# Research: sources/bpf-next/net/ipv4/netfilter/nf_tproxy_ipv4.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/netfilter/nf_tproxy_ipv4.c`
- Purpose: IPv4 transparent proxy support helpers for looking up candidate sockets and handling TIME_WAIT corner cases.
- Important symbols: `nf_tproxy_handle_time_wait4()` converts a TCP TIME_WAIT match into a listener lookup when a bare SYN arrives; `nf_tproxy_laddr4()` chooses the local redirect address, preferring a user-specified address then the first non-secondary interface address; `nf_tproxy_get_sock_v4()` performs TCP/UDP listener or established lookups according to `enum nf_tproxy_lookup_t`.
- Dependencies/configuration: uses TCP established/listener lookup APIs, UDP socket lookup, inet device address iteration, and exported tproxy interfaces from `<net/netfilter/nf_tproxy.h>`.
- Integration role: shared helper layer for TPROXY rules and socket redirection logic in Netfilter.
- Risks: UDP “listener vs established” inference is based on `sk_state == TCP_ESTABLISHED` and wildcard bind checks, which is subtle; `nf_tproxy_laddr4()` picks the first primary address on the ingress device, which may be surprising on multi-address interfaces.
- Study notes: for TCP, lookup type matters a lot; for UDP, the same lookup returns a socket that is filtered post hoc into “connected” versus “listener” semantics.

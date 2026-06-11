# Research: sources/bpf-next/net/ipv4/netfilter/nf_socket_ipv4.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/netfilter/nf_socket_ipv4.c`
- Purpose: slow-path IPv4 socket lookup infrastructure for Netfilter matches/targets that need to map packets back to local sockets.
- Important symbols: `extract_icmp4_fields()` parses quoted inner TCP/UDP 4-tuples from ICMP errors; `nf_socket_get_sock_v4()` dispatches to `inet_lookup` or `udp4_lib_lookup`; `nf_sk_lookup_slow_v4()` handles TCP/UDP directly or ICMP-related packets and optionally rewrites lookup destination using conntrack original tuple for SNAT reply traffic.
- Dependencies/configuration: depends on core TCP/UDP lookup APIs and, conditionally, conntrack (`CONFIG_NF_CONNTRACK`) to recover original addresses for reply-direction NATed flows.
- Integration role: supports socket-aware Netfilter features such as transparent proxying / socket matches by providing a protocol-aware local socket resolution path.
- Risks: ignores fragmented IPv4 packets; only TCP/UDP and ICMP quoting TCP/UDP are supported; conntrack rewrite only handles specific reply states (`ESTABLISHED_REPLY`, `RELATED_REPLY`) with `IPS_SRC_NAT_DONE`.
- Study notes: the ICMP path resolves the inner packet tuple, not the outer ICMP tuple. The NAT-aware address rewrite is the non-obvious part that makes socket lookup work on SNAT replies.

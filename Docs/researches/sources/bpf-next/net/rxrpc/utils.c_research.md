# Research: sources/bpf-next/net/rxrpc/utils.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/rxrpc/utils.c`
- Purpose: utility for extracting an RxRPC peer address from an incoming skb.
- Important symbols: `rxrpc_extract_addr_from_skb()`.
- Dependencies/configuration: interprets `skb->protocol`, `udp_hdr()`, `ip_hdr()`, and optionally `ipv6_hdr()` under `CONFIG_AF_RXRPC_IPV6`.
- Integration role: converts packet metadata into `struct sockaddr_rxrpc`, likely for peer lookup, tracing, or call association elsewhere.
- Risks: only handles IPv4 and optional IPv6 UDP transport; unknown Ethernet protocol logs a rate-limited warning and returns `-EAFNOSUPPORT`.
- Study notes: this is transport-address extraction only; it does not parse RxRPC headers.

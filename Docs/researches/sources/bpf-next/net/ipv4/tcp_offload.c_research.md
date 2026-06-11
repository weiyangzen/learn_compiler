# Research: sources/bpf-next/net/ipv4/tcp_offload.c

Source group: `group-004073-e347cf43edd1`
Grouped report: `Docs/researches/groups/group-004073-e347cf43edd1_research.md`

## `sources/bpf-next/net/ipv4/tcp_offload.c`
Purpose: IPv4 TCP GSO/GRO support. It segments large outbound TCPv4 skbs, coalesces inbound flows during GRO, and registers the TCPv4 offload callbacks.

Important symbols/configuration:
- GSO: `tcp4_gso_segment()`, shared `tcp_gso_segment()`, fraglist helpers `__tcp4_gso_segment_list()` / `__tcpv4_gso_segment_list_csum()`.
- GRO: `tcp4_gro_receive()`, `tcp_gro_receive()`, `tcp_gro_complete()`, `tcp4_gro_complete()`, `tcp4_check_fraglist_gro()`.
- Init: `tcpv4_offload_init()` registers `net_hotdata.tcpv4_offload`.

Dependencies/integration:
- Sits between TCP and NIC offload infrastructure: `sk_buff`, GRO/GSO helpers, checksum helpers, netdevice features, inet protocol registration.
- Shared `tcp_gso_segment()` is transport-generic enough to be reused by the v4 wrapper after checksum/pseudo-header prep.

Risks:
- Header/checksum rewriting is delicate, especially for fraglists, timestamp propagation, and destructor/sk memory-account transfer.
- GRO merge rules compare ports, flags, ACK sequence, options, checksum state, and decryption state; mistakes can silently corrupt reassembly assumptions.
- `SKB_GSO_TCP_ACCECN` propagation means ECN/CWR handling must stay aligned with newer TCP option semantics.

Study notes:
- Outbound path: validate headers/checksum state, segment, then rewrite per-segment seq/checksum metadata.
- Inbound path: lookup same-flow skb, decide whether to flush, merge if safe, then mark final gso type/count on completion.

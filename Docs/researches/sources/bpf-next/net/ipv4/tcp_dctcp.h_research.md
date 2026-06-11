# Research: sources/bpf-next/net/ipv4/tcp_dctcp.h

Source group: `group-004071-d7276d50b9c9`
Grouped report: `Docs/researches/groups/group-004071-d7276d50b9c9_research.md`

## `sources/bpf-next/net/ipv4/tcp_dctcp.h`
- Purpose: tiny inline helper header for DCTCP receiver-side CE/ECE/CWR ACK state handling.
- Important symbols: `dctcp_ece_ack_cwr()` toggles `TCP_ECN_DEMAND_CWR`; `dctcp_ece_ack_update()` implements a 2-state CE machine and forces immediate ACKs when CE state flips.
- Dependencies/integration: touches `tcp_sock->ecn_flags`, `inet_csk(sk)->icsk_ack.pending`, and calls `__tcp_send_ack()`. Used from `dctcp_cwnd_event()` in `tcp_dctcp.c`.
- Risks: intentionally manipulates delayed-ACK behavior; correctness depends on `prior_rcv_nxt` being maintained by caller and on event ordering between `CA_EVENT_ECN_IS_CE` / `CA_EVENT_ECN_NO_CE`.
- Study notes: despite being small, this header is protocol-significant: it translates receiver CE transitions into immediate ACK/CWR behavior.

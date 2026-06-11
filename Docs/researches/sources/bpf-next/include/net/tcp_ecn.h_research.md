# Research: sources/bpf-next/include/net/tcp_ecn.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/tcp_ecn.h`

- Purpose: inline TCP ECN/AccECN policy and packet-state helpers for SYN negotiation, feedback validation, CE/ECT accounting, and AccECN option handling.
- Important symbols/configuration: `enum tcp_ecn_mode` encodes inbound/outbound policy combinations; `enum tcp_accecn_option` controls post-negotiation option emission; many helpers gate behavior on `tcp_ecn_mode_rfc3168()`, `tcp_ecn_mode_accecn()`, `tcp_ecn_mode_pending()`, and sysctls like `sysctl_tcp_ecn`, `sysctl_tcp_ecn_fallback`, `sysctl_tcp_ecn_option_beacon`.
- Dependencies: tightly coupled to `struct tcp_sock`, `struct sock`, `TCP_SKB_CB`, `inet_csk()->icsk_ack.pending`, IP ECN constants from `inet_ecn.h`, congestion-control hooks such as `tcp_ca_needs_ecn()` / `tcp_ca_needs_accecn()` / `tcp_ca_ect_1_negotiation()`, and TCP header ACE/CWR/ECE bits.
- Integration role: called during SYN/SYNACK send/receive, third-ACK validation, per-packet receive accounting, and AccECN option parsing; it bridges wire-level ECN semantics into TCP control-plane fields like `ecn_flags`, `received_ce`, `received_ecn_bytes`, `accecn_opt_demand`.
- Risks/study notes: many helpers assume exact ECN numeric encodings (`BUILD_BUG_ON` guards some of this); counter updates mix 24-bit wire counters with 32-bit state and sign extension, so wraparound logic matters; behavior is config/runtime-policy sensitive and fallback can silently downgrade to RFC3168 or no ECN; several helpers mutate ACK urgency, so packet sequencing context is important.

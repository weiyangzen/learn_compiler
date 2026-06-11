# Research: sources/bpf-next/include/net/tcp_ao.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tcp_ao.h`
Purpose: TCP Authentication Option support structures and interfaces, plus shared auth-option parsing hooks used alongside TCP MD5. Important symbols: `union tcp_ao_addr`, `struct tcp_ao_hdr`, `struct tcp_ao_key`, `struct tcp_ao_info`, static keys `tcp_ao_needed` / `tcp_md5_needed`, and APIs such as `tcp_ao_do_lookup()`, `tcp_ao_transmit_skb()`, `tcp_inbound_ao_hash()`, `tcp_ao_compute_sne()`, `tcp_v4/v6_ao_*` helpers, and `tcp_do_parse_auth_options()`. Dependencies/integration: tightly coupled with `tcp.h`, per-socket/request-socket/timewait TCP state, per-CPU crypto request pools (`tcp_sigpool`), and config gates for both AO and MD5. Risks/study notes: key material layout is variable-sized and alignment-sensitive, replay protection depends on correct SNE handling, and many helpers are stubbed out when `CONFIG_TCP_AO` is off, so feature detection is essential during tracing.

# Research: sources/bpf-next/include/net/transp_v6.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/transp_v6.h`

- Purpose: IPv6 transport-layer declarations for protocol init/exit, ancillary data handling, and proc-style socket dumping.
- Important symbols/configuration: extern `proto` objects (`rawv6_prot`, `udpv6_prot`, `tcpv6_prot`, `pingv6_prot`), init/exit prototypes, `ip6_datagram_recv_*` / `ip6_datagram_send_ctl()`, `LOOPBACK4_IPV6`, `IPV6_SEQ_DGRAM_HEADER`.
- Dependencies: IPv6 flow/cookie types, `seq_file`, socket/skbuff infrastructure.
- Integration role: shared declaration hub for IPv6 transport modules and diagnostics.
- Risks/study notes: mostly declarations; any consumer assumes common control-message behavior is split among the `_common_ctl` and `_specific_ctl` helpers.

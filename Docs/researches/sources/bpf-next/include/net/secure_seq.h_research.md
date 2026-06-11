# Research: sources/bpf-next/include/net/secure_seq.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/secure_seq.h`
- Purpose: prototypes for secure ephemeral port and initial TCP sequence/timestamp offset generation.
- Important symbols: `union tcp_seq_and_ts_off`, `secure_ipv4_port_ephemeral()`, `secure_ipv6_port_ephemeral()`, `secure_tcp_seq_and_ts_off()`, `secure_tcpv6_seq_and_ts_off()`, and inline convenience wrappers `secure_tcp_seq()` / `secure_tcpv6_seq()`.
- Dependencies/integration: depends on `struct net` and uses `init_net` for the simple wrappers; consumed by TCP/IPv4/IPv6 setup paths.
- Risks: security-sensitive API surface; callers choosing `init_net` wrappers instead of per-net variants would bypass namespace-specific entropy context.
- Study notes: the `seq` and `ts_off` are computed together, suggesting shared hashing/state for SYN sequence hardening and timestamp randomization.

# Research: sources/bpf-next/net/ipv4/proc.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/proc.c`
- Purpose: `/proc/net` statistics output for IPv4 socket/memory state and SNMP/netstat counters.
- Important symbols: `sockstat_seq_show()` prints socket and fragment queue usage; large static `snmp_mib` tables define visible field names/order for IP/TCP/UDP/TcpExt/IpExt; `icmp_put()` and `icmpmsg_put()` emit ICMP aggregate and per-type counters; `snmp_seq_show_*()` and `netstat_seq_show()` assemble formatted proc output; `ip_proc_init_net()/exit_net()` register `sockstat`, `netstat`, and `snmp`.
- Dependencies/configuration: relies on per-net SNMP/statistics storage, seq_file/procfs helpers, MPTCP stats (`mptcp_seq_show`), and CPU-folding helpers for per-cpu counters.
- Integration role: user-visible monitoring surface for many IPv4 counters and socket inventory statistics.
- Risks: field ordering and naming are ABI-like for proc consumers; fallback paths exist when temporary buffer allocation fails; mixed 32/64-bit counter handling must match underlying statistic layout.
- Study notes: most of the file is data tables defining output schema. The formatting functions are straightforward but important because tools parse these exact lines.

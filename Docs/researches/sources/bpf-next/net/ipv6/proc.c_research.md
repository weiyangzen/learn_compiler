# Research: sources/bpf-next/net/ipv6/proc.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/proc.c`
- Purpose: procfs reporting for IPv6 socket usage and SNMP/MIB counters.
- Important symbols/config: creates per-net `/proc/net/sockstat6`, `/proc/net/snmp6`, and `/proc/net/dev_snmp6/*`. Static MIB descriptor tables map names to counter indexes.
- Integration role: `sockstat6_seq_show()` reports in-use TCP6/UDP6/RAW6 sockets and fragment queue counts/memory. `snmp6_seq_show()` and `snmp6_dev_seq_show()` emit global and per-interface IPv6/ICMPv6/UDPv6 statistics by aggregating percpu counters or reading atomic arrays.
- Dependencies: procfs seq APIs, SNMP batching helpers, per-net registration, `inet6_dev` stats structures.
- Risks/study notes: `snmp6_seq_show_icmpv6msg()` prints both compatibility names and numeric `TypeN` entries, so some counters intentionally appear in two naming schemes. Device registration requires `proc_net_devsnmp6` to exist first.

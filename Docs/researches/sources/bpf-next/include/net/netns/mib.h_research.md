# Research: sources/bpf-next/include/net/netns/mib.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/mib.h`
Provides per-netns SNMP/MIB statistic holders through `DEFINE_SNMP_STAT` macros for IPv4/IPv6/TCP/UDP/ICMP/XFRM/TLS/MPTCP as enabled by config. This is pure stats storage, with the main study point being conditional struct shape changes across configs.

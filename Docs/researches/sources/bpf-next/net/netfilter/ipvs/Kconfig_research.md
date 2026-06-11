# Research: sources/bpf-next/net/netfilter/ipvs/Kconfig

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipvs/Kconfig`
- Purpose: Kconfig surface for IPVS core, protocol modules, schedulers, helper modules, and sizing/debug knobs.
- Important symbols/configuration: top-level `IP_VS`; optional `IP_VS_IPV6`, `IP_VS_DEBUG`, `IP_VS_TAB_BITS`; protocol toggles for TCP/UDP/AH/ESP/SCTP; scheduler tristates (`RR`, `WRR`, `LC`, `WLC`, `FO`, `OVF`, `LBLC`, `LBLCR`, `DH`, `SH`, `MH`, `SED`, `NQ`, `TWOS`); helper configs `IP_VS_FTP`, `IP_VS_NFCT`, `IP_VS_PE_SIP`; scheduler table-size tunables `IP_VS_SH_TAB_BITS` and `IP_VS_MH_TAB_INDEX`.
- Dependencies: core depends on `INET`, `NETFILTER`, and conntrack availability; IPv6 support selects `NF_DEFRAG_IPV6`; SCTP selects `NET_CRC32C`; FTP helper depends on conntrack/NAT/FTP tracker; SIP persistence depends on UDP and SIP conntrack.
- Integration role: drives which objects the Makefile links into `ip_vs.o` or as separate modules, and exposes memory/performance tradeoffs such as connection table size.
- Risks: `IP_VS_TAB_BITS` directly impacts memory footprint and collision rate; enabling helpers pulls in conntrack/NAT dependencies and changes runtime behavior.
- Study notes: the help text documents supported load-balancing methods and explains that `conn_tab_bits` can also be overridden at module/kernel-command-line time.

# Research: sources/bpf-next/net/mpls/Kconfig

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mpls/Kconfig`
- Purpose: MPLS build configuration for core support, routing, GSO helper, and IP-over-MPLS tunnels.
- Important symbols: `MPLS`, `NET_MPLS_GSO`, `MPLS_ROUTING`, `MPLS_IPTUNNEL`.
- Dependencies: routing needs `NET_IP_TUNNEL` and `PROC_SYSCTL`; IP tunnel support depends on `LWTUNNEL` and `MPLS_ROUTING`.
- Integration role: determines which MPLS implementation units are built in this tree subset.
- Risks: no code shown here, but config dependencies imply some features are only meaningful with specific tunnel/sysctl infrastructure enabled.
- Study notes: top-level `MPLS` defaults off.

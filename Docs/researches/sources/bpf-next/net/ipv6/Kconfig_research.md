# Research: sources/bpf-next/net/ipv6/Kconfig

Source group: `group-004075-cf2315678ed1`
Grouped report: `Docs/researches/groups/group-004075-cf2315678ed1_research.md`

## `sources/bpf-next/net/ipv6/Kconfig`
- Purpose and role: configuration surface for the IPv6 stack and many optional features, including IPsec transforms, tunnels, routing features, multicast, SRv6, FOU, and related dependencies/selects.
- Important symbols and dependencies: top-level `IPV6`, transform configs (`INET6_AH`, `INET6_ESP`, `INET6_IPCOMP`, `INET6_ESP_OFFLOAD`, `INET6_ESPINTCP`), tunnel configs (`IPV6_SIT`, `IPV6_TUNNEL`, `IPV6_GRE`, `IPV6_FOU*`, `IPV6_VTI`), routing/multicast options, and numerous `select` relationships into XFRM, DST cache, LWTUNNEL, crypto, and netfilter.
- Risks and study notes: many visible source files in this work item are conditionally compiled based on these symbols; build behavior and available UDP/XFRM tunnel paths differ materially with `CONFIG_IPV6`, `CONFIG_XFRM`, and transform/tunnel booleans/tristates.

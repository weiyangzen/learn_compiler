# Research: sources/bpf-next/tools/testing/selftests/net/bareudp.sh

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/bareudp.sh`
Comprehensive topology test for bareudp encapsulation over IPv4 and IPv6, carrying IPv4, IPv6, and MPLS-unicast payloads. It builds four namespaces in a line, configures underlay veth pairs, overlay addressing/routes, then programs TC `flower + tunnel_key + mirred` filters into intermediate namespaces and runs reachability checks for each payload/underlay combination, including multiproto mode. Dependencies are `iproute2` bareudp support, `tc`, MPLS sysctls, namespace helpers, and ping/ping6. Risks are setup size and reliance on exact TC/bareudp feature support; as research material this file is the clearest executable documentation of bareudp usage patterns.

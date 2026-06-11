# Research: sources/bpf-next/tools/testing/selftests/net/vrf_route_leaking.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/vrf_route_leaking.sh`
- Purpose: verifies ICMP error routing, traceroute hops, MTU errors, and local socket behavior across leaked routes between VRFs in symmetric and asymmetric topologies.
- Important symbols/config: `setup_sym`, `setup_asym`, `check_connectivity*`, `ipv4_*`/`ipv6_*` test functions; `DEFAULT_TTYPE=sym`.
- Dependencies/integration: `lib.sh`, `nettest`, `traceroute`/`traceroute6`, `ping`/`ping6`, VRF support.
- Risks/study notes: many assertions are grep matches against command output strings; topology setup is large and stateful, so this file is worth reading together with the comments at the top.

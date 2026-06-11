# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_flat.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_flat.sh`
Thin test driver for the “flat” IP6GRE topology defined in `ip6gre_lib.sh`, running IPv4-in-IPv6 traffic, IPv6-in-IPv6 traffic, MTU-change handling, and remote-endpoint reconfiguration. Most logic is delegated to the sourced library, so the visible integration role is orchestration and lifecycle rather than protocol details.

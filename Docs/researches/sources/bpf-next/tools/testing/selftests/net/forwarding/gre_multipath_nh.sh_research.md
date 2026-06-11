# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/gre_multipath_nh.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/gre_multipath_nh.sh`
Extends the GRE multipath case to use nexthop objects and a shared nexthop group (`nhid 103/203`) for both IPv4 and IPv6 routes, then mutates weights via `ip nexthop replace`. Dependencies include IPv6 nexthop object support and `tc` counters; the study angle is route indirection through NH objects rather than direct per-route nexthops.

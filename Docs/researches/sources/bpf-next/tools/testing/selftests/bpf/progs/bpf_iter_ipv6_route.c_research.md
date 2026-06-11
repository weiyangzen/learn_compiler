# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_ipv6_route.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_ipv6_route.c`
IPv6 route iterator pretty-printer using `CONFIG_IPV6_SUBTREES`, nexthop selection, and route/device fields to mimic proc-style output. Integration role is iterator coverage for routing tables; risk is direct dependence on kernel route struct layout and unhandled multipath called out in comments.

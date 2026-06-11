# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/gre_inner_v6_multipath.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/gre_inner_v6_multipath.sh`
Same topology/pattern as the inner-v4 test, but for IPv6 payload over GRE/IPv4, again using underlay weight changes and `tc` counter deltas to evaluate spread. Visible risk: `ping_ipv6()` calls `ping_test` rather than `ping6_test`, which looks like a real typo if `lib.sh` distinguishes families.

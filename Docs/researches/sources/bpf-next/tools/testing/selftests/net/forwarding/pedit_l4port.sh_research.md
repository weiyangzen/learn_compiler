# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/pedit_l4port.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/pedit_l4port.sh`
Purpose: tc `pedit` test for UDP/TCP source and destination port rewrites on IPv4 packets; important symbols are `do_test_pedit_l4port_one()` and the parameter sweep over ports `1`, `11111`, and `65535`; it depends on `lib.sh` and `tc_common.sh` with the same simple bridge topology used by the other pedit scripts; study note: there is an unused `ping_ipv6()` helper, but `ALL_TESTS` only covers IPv4 reachability plus L4 port edits.

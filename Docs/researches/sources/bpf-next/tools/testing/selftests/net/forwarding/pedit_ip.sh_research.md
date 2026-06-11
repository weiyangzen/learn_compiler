# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/pedit_ip.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/pedit_ip.sh`
Purpose: tc `pedit` test for IPv4 and IPv6 source/destination address rewrites on a simple bridged path; important symbols are `do_test_pedit_ip()`, `do_test_pedit_ip4()`, and `do_test_pedit_ip6()`, with probes matching rewritten `src_ip`/`dst_ip`; it depends on `lib.sh` and `tc_common.sh`; integration role is basic L3-header rewrite validation under both ingress and egress tc hooks.

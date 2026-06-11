# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/gre_multipath_nh_res.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/gre_multipath_nh_res.sh`
Resilient-nexthop-group variant of the previous test, creating groups with `type resilient buckets 512 idle_timer 0` and then verifying weighted distribution for IPv4 and IPv6 traffic. It is structurally the same as `gre_multipath_nh.sh`; the differentiator is resilient bucket assignment behavior under weight changes.

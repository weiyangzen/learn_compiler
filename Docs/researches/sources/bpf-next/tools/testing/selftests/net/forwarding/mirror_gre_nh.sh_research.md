# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_nh.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_nh.sh`
Purpose: checks GRE mirror behavior when the remote tunnel endpoint is reachable through a next-hop route rather than directly attached; important config is extra addresses on `$swp3/$h3`, `gt4/gt6` local IP assignment, and explicit route insertion for the IPv4 case; it depends on the standard GRE mirror topology plus rp_filter sysctl control from `lib.sh`; study note: IPv6 lacks the “start failing then add route” subtest because the comment explains a local-address routing limitation.

# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower_port_range.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower_port_range.sh`
Purpose: validates flower source/destination L4 port range matching for IPv4/IPv6 and UDP/TCP, plus a drop case.

Important symbols/configuration: `__test_port_range()` installs matching rules on `$swp1 ingress` and `$swp2 egress`, sends packets at min/mid/max boundary values and outside-range values, then checks only in-range traffic hits. `test_port_range_ipv4_udp_drop()` specifically exercises range matching with `action drop`.

Dependencies: `lib.sh`, `tc_common.sh`, `mausezahn`.

Integration role: focused parser/compare coverage for `src_port A-B` and `dst_port C-D` syntax.

Risks/study notes: the tests cover both symmetric “both ports ranged” and mixed “source range + fixed destination” cases; useful when debugging range offload mismatches.

# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_multipath.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_multipath.sh`
Purpose: legacy multipath-route test using inline `ip route ... nexthop ...` syntax instead of nexthop objects.

Important symbols/configuration: `router1_create()` and `router2_create()` install direct multipath routes with two nexthops; `multipath4_test()`/`multipath6_test()` replace route weights in place, send many UDP flows, then compare egress packet deltas on the two transit links.

Dependencies: `lib.sh`, `mausezahn`, sysctl multipath hash policy, and helper `multipath_eval`.

Integration role: baseline coverage for classic ECMP/weighted multipath behavior without nexthop object infrastructure.

Risks/study notes: unlike the nexthop-object tests, route mutation is route-wide and not reference-counted by ID; useful for comparing old control plane vs `ip nexthop` behavior.

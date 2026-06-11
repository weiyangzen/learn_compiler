# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_mpath_nh.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_mpath_nh.sh`
Purpose: tests nexthop-object-based ECMP/weighted multipath routing, blackhole nexthops, and nexthop statistics.

Important symbols/configuration: `routing_nh_obj()` creates IPv4 and IPv6 nexthop objects/groups (`101-106`, `201-206`) and installs routes via `nhid`; `multipath4_test()`/`multipath6_test()` mutate group weights and compare per-link TX counters against expected ratios via `multipath_eval`. `ping_*_blackhole()` verifies both single blackhole nexthops and blackhole groups fail traffic.

Dependencies: `lib.sh`, `router_mpath_nh_lib.sh`, `ip nexthop`, `jq`, `mausezahn`. Early probe `ip nexthop ls` skips the whole script if the platform lacks nexthop object support.

Integration role: baseline coverage for modern nexthop objects, separate from legacy inline multipath routes.

Risks/study notes: hardcoded nexthop IDs require clean teardown; link-local IPv6 nexthops are reused for IPv4 routes mid-test, so address-family handling is a key kernel surface.

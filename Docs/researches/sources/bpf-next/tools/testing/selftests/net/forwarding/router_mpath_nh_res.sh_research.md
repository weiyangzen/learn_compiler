# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_mpath_nh_res.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_mpath_nh_res.sh`
Purpose: resilient nexthop-group variant of the multipath nexthop tests.

Important symbols/configuration: `routing_nh_obj()` creates `type resilient buckets 512 idle_timer 0` groups; `multipath_test()` systematically varies `idle_timer` (`0`, `120`, `5`) and checks whether weight changes take effect immediately, are deferred, or take effect after idle time. IPv6 path uses `multipath6_l4_test()` explicitly with L4 hashing.

Dependencies: same base dependencies as `router_mpath_nh.sh` plus `router_mpath_nh_lib.sh`.

Integration role: validates resilient hashing semantics rather than plain weighted group semantics.

Risks/study notes: sleeps are semantically important here, not just stabilization delays; expected ratios deliberately change under `idle_timer 120`, so misreading them as ordinary weighted ECMP would be wrong.

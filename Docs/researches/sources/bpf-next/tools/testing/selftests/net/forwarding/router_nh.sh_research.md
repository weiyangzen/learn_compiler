# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_nh.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_nh.sh`
Purpose: simplest nexthop-object smoke test verifying ordinary routing through AF_INET6 nexthop objects shared by IPv4 and IPv6 routes.

Important symbols/configuration: `routing_nh_obj()` creates nexthops `101` and `102` with `ip -6 nexthop add id ... dev ...`, then installs IPv4 and IPv6 routes via `nhid`. The comment explicitly notes AF_INET6 objects are used so both families can share them.

Dependencies: `lib.sh`, `tc_common.sh` (though tc is only used for clsact setup on `$rp2`), `ip nexthop`.

Integration role: minimal correctness check for plain non-group nexthop objects and family-independent route binding.

Risks/study notes: routes are installed in the default table, not per-VRF router tables, so setup relies on overall namespace/VRF arrangement from the harness; no explicit `ip nexthop del` cleanup is present.

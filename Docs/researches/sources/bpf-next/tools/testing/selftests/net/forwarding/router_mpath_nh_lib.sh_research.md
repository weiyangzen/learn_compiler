# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_mpath_nh_lib.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_mpath_nh_lib.sh`
Purpose: shared support for nexthop statistics tests across regular and resilient multipath scripts.

Important symbols/configuration: `nh_stats_do_test()` compares packet deltas from physical TX counters (`$rp12`, `$rp13`) with per-member nexthop stats returned by a passed getter; `nh_stats_test_dispatch()` toggles `hw_stats on/off` for a group and branches depending on JSON `enabled` status from `ip -s -j -d nexthop show`. `check_nhgw16()` probes 16-bit weight support by attempting `group "$nhid,65535"`.

Dependencies: assumes globals like `$rp12`, `$rp13`, `$MZ`, helpers `link_stats_tx_packets_get`, `nh_stats_get`, `nh_stats_get_hw`, `xfail_on_veth`, `absval`, `check_err` from `lib.sh`.

Integration role: encapsulates all software-vs-hardware nexthop stat validation, keeping per-topology scripts focused on route setup.

Risks/study notes: tolerance is hardcoded to `< 10` packets; missing `hw_stats` support is treated as skip rather than failure, which matters when interpreting CI signal quality.

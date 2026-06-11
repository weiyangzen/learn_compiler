# Research: sources/bpf-next/tools/testing/selftests/net/fib_tests.sh

Source group: `group-004641-4a7789fa2077`
Grouped report: `Docs/researches/groups/group-004641-4a7789fa2077_research.md`

## `sources/bpf-next/tools/testing/selftests/net/fib_tests.sh`
- Purpose: broad FIB behavior regression suite covering route removal on device events, route add/append/replace semantics, metric handling, source-address cleanup, notifications, garbage collection, multicast/broadcast edge cases, policy-routing interactions, and multipath behavior.
- Important symbols/configuration: `TESTS` enumerates many sub-suites; `setup()` creates a basic dummy-backed namespace; `route_setup()` and `forwarding_setup()` build richer routed topologies; helpers `add_route*`, `check_route*`, `run_cmd`, `check_expected`, `link_stats_get`, and load-balance helpers organize repeated assertions.
- Dependencies: `lib.sh`; `ip` with `fibmatch`; optional tools per test include `ping6`, `ra6`, `rd6`, `socat`, `iptables`, `ip6tables`, `jq`, `bc`, `perf`, `mausezahn`, `ethtool`, `tc`.
- Integration role: exercises route ABI and kernel behavior from several angles: device unregister/down/carrier transitions, DSCP/dsfield lookup, IPv4-over-IPv6 gateways, VRF interactions, address metric propagation, GC of expiring IPv6 routes, RA-learned route promotion, and multipath lookup/load balancing.
- Risks: extremely broad and therefore brittle; many tests depend on optional tooling and kernel tracepoints. Output matching is string-based. Some cases depend on timers and sleeps. `fib4_nexthop()` is visibly unfinished (`<<< write me >>>`), so IPv4 nexthop coverage in `fib_nexthop_test()` is partial.
- Study notes: the script is split between “event reaction” tests near the top and “route semantic” tests later. The most ABI-relevant helpers are `add_route*`/`check_route*`, because they encode expected userspace-visible formatting after kernel merges, replacements, or metric changes.

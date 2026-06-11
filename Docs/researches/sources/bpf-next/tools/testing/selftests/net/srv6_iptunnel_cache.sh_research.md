# Research: sources/bpf-next/tools/testing/selftests/net/srv6_iptunnel_cache.sh

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/srv6_iptunnel_cache.sh`
- Purpose: regression test for seg6 lwtunnel dst-cache isolation between forwarded and locally generated packets on the same CPU.
- Important symbols/config: fixed SID `fc00::100`, destination `cafe::1`, static MACs, route-table `100`, and an `ip rule add iif veth-r0 lookup 100` that makes the SID reachable only for forwarded traffic.
- Core implementation: sets up three namespaces (`NS_SRC`, `NS_RTR`, `NS_DST`), installs an encap route on the router, a blackhole route for the SID in `main`, and an `End.DT6` decap route on the destination. `test_cache_isolation()` does local ping fail -> forwarded ping succeed -> local ping must still fail.
- Dependencies/integration: sources `lib.sh`; requires `ip`, `ping`, `sysctl`, `taskset`. The per-CPU nature of dst_cache is handled explicitly with `taskset -c 0`.
- Risks/study notes: this is a narrowly targeted repro, so any topology break causes `SKIP` instead of `FAIL`; the test is sensitive to CPU affinity semantics and assumes the cache-sharing bug would manifest only when both paths hit the same CPU.

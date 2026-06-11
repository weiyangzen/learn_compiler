# Research: sources/bpf-next/tools/testing/selftests/net/ipv6_route_update_soft_lockup.sh

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ipv6_route_update_soft_lockup.sh`
- Purpose: stress test for a potential kernel soft lockup during frequent IPv6 route refresh while high-rate TCP traffic is in flight.
- Important symbols/configuration:
  - Duration and churn knobs: `TEST_DURATION=300`, `ROUTING_TABLE_REFRESH_PERIOD=0.01`, `IPV6_NEXTHOP_ADDR_COUNT=128`, `IPERF3_BITRATE=300m`.
  - Topology: `source_ns` and `sink_ns` connected by one veth; sink loopback hosts service IP, while many nexthop IPv6 addresses are installed on sink veth.
  - `test_soft_lockup_during_routing_table_refresh()` starts multiple `iperf3` servers/clients and a background loop that repeatedly adds/deletes a multipath route to the sink loopback IP.
  - Temporarily sets `kernel.softlockup_panic=1` so a detected lockup panics instead of leaving the host in a degraded state.
- Dependencies/integration:
  - Sources `lib.sh` for namespace helpers and `wait_local_port_listen`.
  - Requires `iperf3`, `bc`, `nproc`, `sysctl`, and root.
- Risks/notes:
  - This is intentionally invasive and host-affecting; comments warn about virtualized environments and machine-performance sensitivity.
  - Cleanup logic aggressively kills namespace-contained `iperf3`/shell loops and treats undeletable survivors as evidence of an in-progress lockup.
  - Because success is “no panic/lockup during interval,” it is a probabilistic stress test, not a deterministic correctness proof.

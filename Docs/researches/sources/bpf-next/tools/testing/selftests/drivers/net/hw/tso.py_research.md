# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/tso.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/tso.py`
Purpose: validate hardware TCP segmentation offload and tunnel/GSO-partial variants by comparing transmitted payload against queue-level LSO counters. Important symbols are `run_one_stream()` which sends 4 MiB over a socket and inspects `tx-hw-gso-packets` / `tx-hw-gso-wire-packets`, `build_tunnel()` for VXLAN/GRE topologies on local and remote ends, `query_nic_features()` caching feature/support state, and `test_builder()` generating many per-feature/per-encapsulation cases. Dependencies are `NetDrvEpEnv`, `EthtoolFamily`, `NetdevFamily`, `socat`, direct sockets with `TCP_INFO` and `TIOCOUTQ`, `ethtool -K`, and qstats. Risks/study notes: assertions are heuristic because retransmits and system noise exist, tests aggressively toggle feature state including `tx-gso-partial` and `tx-tcp-mangleid-segmentation`, and some capability detection depends on whether enabling all HW features succeeds.

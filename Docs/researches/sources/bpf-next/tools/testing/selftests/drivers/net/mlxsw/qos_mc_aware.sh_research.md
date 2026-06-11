# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_mc_aware.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_mc_aware.sh`
- Purpose: selftest for mlxsw multicast-aware QoS behavior under mixed multicast flood and tagged unicast load; verifies UC throughput degradation stays within expected bounds and that broadcast ARPs still pass during UC overload.
- Key symbols/config: `ALL_TESTS`, `h1_create`/`h2_create`/`h3_create`, `switch_create`, `run_uc_measure_rate`, `test_mc_aware`, `test_uc_aware`; uses 10K MTU, VLAN 111 with `egress-qos-map 0:1`, `tbf` on `$swp3`, `prio` qdisc mapping all priorities to band 7, and devlink pool/TC threshold tuning.
- Dependencies / study notes / risks: sources `lib.sh`, `devlink_lib.sh`, `qos_lib.sh`; relies on `start_traffic`, `measure_rate`, `ethtool_stats_get`, `bc`, and deferred cleanup. Timing and throughput assertions are hardware-sensitive, and the degradation window `15%..25%` is explicitly tied to a 200 Mbps multicast shaper assumption.

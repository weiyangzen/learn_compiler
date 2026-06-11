# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/sch_ets_tests.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_ets_tests.sh`
Purpose: common ETS behavioral assertions for strict priority and DWRR.

Important symbols/configuration: `WS` encodes band mode/quantum (`0` means strict); `__ets_dwrr_test()` starts selected streams, samples per-stream byte counters, then uses `strict_eval`, `notraf_eval`, or `multipath_eval` based on `WS`. `ets_qdisc_setup()` synthesizes `WS` and drives `ets_change_qdisc`.

Dependencies: expects global callbacks/variables from the driver and core layer: `$put`, `collect_stats`, `ets_start_traffic`, `ets_change_qdisc`, traffic helpers.

Integration role: central test oracle for all ETS drivers.

Risks/study notes: evaluation is statistical and time-based, so noisy environments can cause false negatives; `ets_test_plug()` is a structural test for qdisc replacement/class hierarchy rather than throughput fairness.

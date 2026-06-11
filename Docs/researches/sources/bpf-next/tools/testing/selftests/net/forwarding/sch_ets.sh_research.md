# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/sch_ets.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_ets.sh`
Purpose: slow-path driver for ETS qdisc tests.

Important symbols/configuration: sources `sch_ets_core.sh`, sets `ALL_TESTS`, and implements `switch_create()` plus the required `collect_stats()` callback. `switch_create()` places a `tbf` bottleneck on `$swp2` and sets `PARENT="parent 1:"` so ETS is nested beneath it.

Dependencies: `sch_ets_core.sh`, `qdisc_parent_stats_get`, `defer`, and tc qdisc support.

Integration role: concretizes the generic ETS template for software-path testing by enforcing egress congestion.

Risks/study notes: DWRR behavior only manifests if the bottleneck is active; without overcommitment, many assertions in the shared test layer would be meaningless.

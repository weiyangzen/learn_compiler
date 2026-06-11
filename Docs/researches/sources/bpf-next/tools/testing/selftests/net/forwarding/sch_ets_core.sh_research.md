# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/sch_ets_core.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_ets_core.sh`
Purpose: reusable topology/setup layer for ETS qdisc tests.

Important symbols/configuration: defines 3 VLAN-based streams with 802.1p mappings; exposes callbacks `ets_start_traffic()` and `ets_change_qdisc()`. `ets_change_qdisc_priomap()` configures ETS with a `priomap`, while `ets_change_qdisc_classifier()` instead installs basic filters mapping `meta(priority)` to bands.

Dependencies: `lib.sh`, `sch_ets_tests.sh`, traffic helpers like `start_traffic`, `defer`, VRF setup helpers.

Integration role: separates hardware/software-specific driver logic from common ETS topology and qdisc-programming logic.

Risks/study notes: `QDISC_DEV` state tracks whether `tc qdisc add` or `change` should be used; classifier mode only installs filters on initial add, so callers depend on persistent filter layout across later `change` operations.

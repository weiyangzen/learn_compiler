# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_prio.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_prio.sh`
Purpose: thin wrapper selecting PRIO as the parent qdisc arrangement for shared TBF tests.

Important symbols/configuration: sets `QDISC="prio bands"` and sources `sch_tbf_etsprio.sh`.

Dependencies: same shared TBF infrastructure as the ETS wrapper.

Integration role: alternate entrypoint for PRIO-backed class shaping coverage.

Risks/study notes: because the implementation is shared, any ETS/PRIO divergence is encoded indirectly through the `QDISC` string passed to tc.

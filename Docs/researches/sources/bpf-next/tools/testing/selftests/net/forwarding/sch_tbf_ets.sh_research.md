# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_ets.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_ets.sh`
Purpose: thin wrapper selecting ETS as the parent qdisc arrangement for shared TBF tests.

Important symbols/configuration: sets `QDISC="ets strict"` and sources `sch_tbf_etsprio.sh`.

Dependencies: entirely depends on the shared implementation in `sch_tbf_etsprio.sh` and `sch_tbf_core.sh`.

Integration role: parameterized entrypoint to reuse one test body for ETS vs PRIO.

Risks/study notes: behavior differences are inherited from the string expansion in the shared file; this script itself has no cleanup/setup logic.

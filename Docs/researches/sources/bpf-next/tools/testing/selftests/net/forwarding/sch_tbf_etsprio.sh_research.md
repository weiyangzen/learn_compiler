# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_etsprio.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_etsprio.sh`
Purpose: shared implementation for “TBF as child of ETS/PRIO” and “ETS/PRIO as child of root TBF”.

Important symbols/configuration: `QDISC_TYPE=${QDISC% *}` derives a display label; `tbf_test()` installs `$QDISC` at root with child TBFs on bands `10:3` and `10:2`; `tbf_root_test()` reverses the hierarchy with root TBF and child `$QDISC`.

Dependencies: `sch_tbf_core.sh`, tc qdisc/class operations.

Integration role: removes duplication between ETS and PRIO variants while preserving separate topologies of parent/child qdisc placement.

Risks/study notes: PRIO requires at least 3 bands even though only two are used, which is why the map is always 3-band; `sch_tbf_pre_hook` is an optional extension point before running tests.

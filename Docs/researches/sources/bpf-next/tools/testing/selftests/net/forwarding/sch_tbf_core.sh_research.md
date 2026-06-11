# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_core.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_core.sh`
Purpose: common topology and rate-measurement code for TBF shaping tests, including per-class shaping under parent qdiscs.

Important symbols/configuration: creates two VLAN streams (`10`, `11`) with priority mapping; `do_tbf_test()` measures ingress bytes on `$h2` over 10 seconds and compares observed rate to expected Mbit/s within 5%. `switch_create()` builds VLAN-aware bridges between `$swp1` and `$swp2`.

Dependencies: `lib.sh`, tc filter/qdisc helpers, traffic helpers, `TCFLAGS` from environment/harness.

Integration role: shared substrate for root TBF, TBF-under-ETS, and TBF-under-PRIO tests.

Risks/study notes: the rate check assumes TBF uses decimal megabits; byte counters are inferred through tc ingress filters on `$h2`, so classifier correctness is part of the measurement path.

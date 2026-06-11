# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_root.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_tbf_root.sh`
Purpose: tests a simple root TBF without PRIO/ETS layering.

Important symbols/configuration: `tbf_test_one()` installs a root `tbf` on `$swp2` with handle `108:` and validates stream 10 at `400Mbit`; `ALL_TESTS` only includes baseline ping plus the TBF test.

Dependencies: `sch_tbf_core.sh` and its topology/measurement helpers.

Integration role: simplest shaping baseline against which the layered variants can be compared.

Risks/study notes: only one VLAN stream is measured, so it does not cover class differentiation; still useful for isolating plain TBF datapath issues from hierarchy issues.

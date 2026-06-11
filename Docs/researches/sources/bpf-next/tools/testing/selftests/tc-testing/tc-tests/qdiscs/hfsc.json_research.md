# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/hfsc.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/hfsc.json`
Purpose: base `hfsc` qdisc/class coverage plus one semantic regression where an inner RT class forces parent upgrade to SC. Important symbols are class service curves `sc`, `ul`, `rt`, `ls`, derived `m1/d/m2` echo with `umax/dmax`, and `default 11` setup for child class creation. Dependencies: `nsPlugin` only. Integration role: validates class curve parsing and user-visible transformation of HFSC scheduling state. Risks/study notes: these tests verify the printed normalized curves rather than traffic behavior; the upgrade case is high-value because it encodes scheduler semantics, not just parsing.

# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/htb.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/htb.json`
Purpose: root `htb` and class parameter coverage. Important symbols are root options `default`, `r2q`, `direct_qlen` and class options `rate`, `burst`, `mpu`, `prio`, `ceil`, `cburst`, `mtu`, `quantum`; verification relies on normalized class echo such as computed bursts and default ceil behavior. Dependencies: `nsPlugin` only. Integration role: foundational parser/echo suite for the most common classful shaper in the tree. Risks/study notes: class output exposes computed values (`1600b`, `2Kb`) rather than raw inputs, so these tests double as unit-conversion checks and may fail if rate-table calculation rules change.

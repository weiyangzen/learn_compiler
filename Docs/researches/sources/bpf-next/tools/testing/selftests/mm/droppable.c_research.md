# Research: sources/bpf-next/tools/testing/selftests/mm/droppable.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/droppable.c`
Purpose: one-test program validating `MAP_DROPPABLE` semantics under memory pressure.

Important symbols/configuration: allocates 128 MiB anonymous droppable mapping, fills/checks each page, forks child that continuously allocates memory until parent observes at least one dropped zeroed page, then reports pass.

Dependencies: `MAP_DROPPABLE` kernel support, `fork`, memory pressure from child allocations, kselftest.

Integration role: simple functional test for a newer mapping flag’s reclaim/drop behavior.

Risks: uses `assert()` heavily instead of structured failure reporting; child loops forever until killed; assumes dropped pages read back as zero.

Study notes: it does not try to measure how much is dropped, only that drop eventually occurs under pressure.

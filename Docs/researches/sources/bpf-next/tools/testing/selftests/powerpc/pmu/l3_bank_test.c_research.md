# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/l3_bank_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/l3_bank_test.c`
Purpose: regression test for L3 bank handling, referencing a historical fix. Important symbols/config: allocates a sparse-touch buffer, opens raw event `0x84918F`, performs cache-touch workload, then requires non-zero `running/enabled` counts. Integration role: older functional PMU test outside the event-code/sampling families. Risks/study notes: it proves the event ran, not a precise count; commit reference in comment is valuable historical context.

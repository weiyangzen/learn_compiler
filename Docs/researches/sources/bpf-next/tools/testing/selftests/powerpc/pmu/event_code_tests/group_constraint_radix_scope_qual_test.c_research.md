# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_radix_scope_qual_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_radix_scope_qual_test.c`
Purpose: tests ISA v3.1 group constraint on `radix_scope_qual` event bits. Important symbols/config: `EventCode_1/2`, explicit ISA 3.1 gate, and a mismatched sibling `0x200fc` expected to fail. Integration role: covers a field that is reserved on older PMUs and meaningful on newer ones. Risks/study notes: comments have minor typos, but behavior intent is clear: one-bit compatibility across the whole group.

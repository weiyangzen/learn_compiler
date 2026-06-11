# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_direct_stack_access_wraparound.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_direct_stack_access_wraparound.c`
- Purpose: tests rejection of huge positive arithmetic on frame pointer causing 32-bit wraparound/out-of-range stack access.
- Important symbols/config: three simple socket programs differ only in added constants and expected diagnostics.
- Dependencies/integration: no helpers; pure pointer arithmetic validation.
- Risks/study notes: useful for understanding that verifier tracks stack pointer arithmetic in a way that resists integer-wraparound tricks. Error wording changes slightly depending on how far the computed offset drifts.

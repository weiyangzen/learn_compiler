# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_int_ptr.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_int_ptr.c`
- Purpose: tests helper argument validation for “pointer to long” out-parameters, using `bpf_strtoul`.
- Important symbols/config: cases cover uninitialized, half-uninitialized, misaligned, undersized, and fully initialized stack slots passed as result pointer.
- Dependencies/integration: attached to `socket` and `cgroup/sysctl`; only helper used is `bpf_strtoul`.
- Risks/study notes: verifier cares about alignment and available writable size more than prior initialization for helper-written out params. The contrasting half-initialized success vs undersized/misaligned failures makes the calling convention explicit.

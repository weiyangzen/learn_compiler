# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf180.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/pyperf180.c`
Purpose: instantiate `pyperf.h` with `STACK_MAX_LEN 180` and conditional `UNROLL_COUNT 90` for old BPF CPU versions or Clang 18. Study note: the file documents a real compiler/code-size hazard and encodes the mitigation in preprocessor logic.

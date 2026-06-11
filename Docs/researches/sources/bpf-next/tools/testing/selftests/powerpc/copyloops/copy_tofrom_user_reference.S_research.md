# Research: sources/bpf-next/tools/testing/selftests/powerpc/copyloops/copy_tofrom_user_reference.S

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/copy_tofrom_user_reference.S`
Purpose: provide a simple byte-wise reference implementation with exception-table fixups for validating faulting copy routines. It exposes `copy_tofrom_user_reference` and returns remaining bytes using `ctr`. Integration is with `exc_validate.c` as the oracle for expected behavior; the important point is that correctness beats performance here.

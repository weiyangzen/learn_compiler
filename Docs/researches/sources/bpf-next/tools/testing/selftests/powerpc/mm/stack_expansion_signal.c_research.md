# Research: sources/bpf-next/tools/testing/selftests/powerpc/mm/stack_expansion_signal.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/stack_expansion_signal.c`
Tests whether signal delivery itself can expand the stack without faulting: child recurses to a configurable depth, notifies the parent, then waits for `SIGUSR1` and reports success. Dependencies are `../pmu/lib.h` pipe helpers and the stack-base alignment heuristic; risk is that it validates one delivery style (`SIGUSR1` to a stopped recursion) rather than all signal-stack edge cases.

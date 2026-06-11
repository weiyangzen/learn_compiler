# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/count_instructions.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/count_instructions.c`
Counts instructions around an assembly 32-instruction loop using perf events for instructions and cycles, calibrates null-loop overhead, then checks measured counts stay within a 0.0001% tolerance. Dependencies are `event.h`, `lib.h`, `utils.h`, `prctl(PR_TASK_PERF_EVENTS_*)`, and `thirty_two_instruction_loop`; study note is that correctness hinges on the loop body really remaining 32 instructions.

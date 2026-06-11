# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/global_func_dead_code.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/global_func_dead_code.c`
Purpose: verifies freplace attach targets only exist for non-eliminated global subprograms. Important symbols are `verifier_global_subprogs__open()`, enabling `chained_global_func_calls_success`, and two `freplace_dead_global_func` loads targeting `global_good` vs `global_dead`. Dependencies: verifier skeleton and freplace skeleton, plus verifier log buffer inspection. Risks/study notes: the key ABI signal is the log substring `"Subprog global_dead doesn't exist"`.

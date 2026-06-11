# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/count_stcx_fail.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/count_stcx_fail.c`
Similar calibration-based perf test, but also counts raw `PM_STCX_FAIL` events while running a loop with LL/SC pairs and adjusts expected instructions by `10 * stcx_fail_count`. Dependencies match `count_instructions.c` plus the raw event encoding and `thirty_two_instruction_loop_with_ll_sc`; risk is the hard-coded “10 instructions per fail” model.

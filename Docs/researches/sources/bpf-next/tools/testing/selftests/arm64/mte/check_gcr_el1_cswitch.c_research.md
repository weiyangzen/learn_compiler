# Research: sources/bpf-next/tools/testing/selftests/arm64/mte/check_gcr_el1_cswitch.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_gcr_el1_cswitch.c`
- Purpose: stresses `PR_SET/GET_TAGGED_ADDR_CTRL` consistency across thread context switches and many forked processes.
- Important symbols/config: `NUM_ITERATIONS 1024`, `MAX_THREADS 5`, `THREAD_ITERATIONS 1000`, `execute_thread()`, `mte_gcr_fork_test()`.
- Dependencies: pthreads, `prctl(PR_SET/GET_TAGGED_ADDR_CTRL)`, `mte_common_util.h`, `kselftest`.
- Integration role: validates preservation of MTE control register state under concurrent scheduling pressure.
- Risks/study notes: uses `rand()`-derived masks and TCF modes, so failures may be schedule-sensitive; thread join stores return values into `int` slots cast from pointers, which is crude but serviceable in this test context.

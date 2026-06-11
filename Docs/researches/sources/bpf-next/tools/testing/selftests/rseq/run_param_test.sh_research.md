# Research: sources/bpf-next/tools/testing/selftests/rseq/run_param_test.sh

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/run_param_test.sh`
- Purpose: orchestration script for the large `param_test` matrix, including default runs, delay injection runs, legacy mode, optimized mode, compare-twice builds, and mm_cid builds.
- Important symbols/config: `TEST_LIST`, `TEST_NAME`, `REPS`, `SLOW_REPS` (declared but unused here), `NR_THREADS=6*NR_CPUS`, `do_tests()`, `inject_blocking()`, and `GLIBC_TUNABLES` export.
- Dependencies/integration: invokes `param_test`, `param_test_compare_twice`, `param_test_mm_cid`, `param_test_mm_cid_compare_twice`, and `check_optimized`.
- Risks: heavy runtime cost on large CPU-count systems; assumes binaries exist in cwd; `SLOW_REPS` being unused suggests stale tuning; uses backtick command substitution and shell arrays, so portability is bash-specific.
- Study notes: this script is the clearest manifest of intended coverage across primitive types, instrumentation modes, and libc registration modes.

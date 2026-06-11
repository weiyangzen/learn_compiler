# Research: sources/bpf-next/tools/testing/selftests/rseq/slice_test.c

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/slice_test.c`
- Purpose: kselftest-harness test for the rseq time-slice extension facility, measuring request/grant/yield behavior under controlled scheduler noise.
- Important symbols/config: `PR_RSEQ_SLICE_EXTENSION*`, `__NR_rseq_slice_yield`, `struct noise_params`, fixture `slice_ext`, variants controlling total/slice/noise/sleep durations, `noise_thread`, and the main `TEST_F(slice_ext, slice_test)` counters (`success`, `yielded`, `scheduled`, `raced`, `aborted`).
- Dependencies/integration: uses `rseq.h`, `../kselftest_harness.h`, `prctl()` control plane, and direct access to `struct rseq_abi.slice_ctrl`. Setup registers rseq and pins the process to one CPU before starting an interfering thread.
- Risks: depends on experimental/new kernel interfaces; numeric syscall/prctl fallbacks are hard-coded. The test prints stats but does not assert specific thresholds, so it is more observational than pass/fail semantic validation once setup succeeds.
- Study notes: useful for understanding the new `slice_ctrl` ABI fields. `no_yield` variant deliberately forces a syscall after grant to study abort behavior.

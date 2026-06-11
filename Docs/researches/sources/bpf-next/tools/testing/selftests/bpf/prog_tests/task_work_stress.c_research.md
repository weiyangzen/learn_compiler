# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_work_stress.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_work_stress.c`
- Purpose: stress test for BPF task-work scheduling and deletion under concurrent `bpf_prog_test_run` load.
- Important symbols: `runner()` loops test runs until error or atomic exit; `task_work_run()` launches 16 scheduler threads plus an optional deleter thread and validates BSS counters like `callback_scheduled`, `schedule_error`, `delete_success`, `callback_success`.
- Dependencies: `task_work_stress.skel.h`, pthreads, atomics, environment variable `BPF_TASK_WORK_TEST_TIME` for runtime tuning.
- Integration role: concurrency/regression harness for task-work infrastructure, using test-run execution instead of external triggers.
- Risks/study notes: all threads share one program fd per role; failures inside worker loops are not surfaced except by stopped progress and final counters; expected `schedule_error > 0` means contention failures are treated as part of success criteria.

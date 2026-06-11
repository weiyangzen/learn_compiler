# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_kfunc.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_kfunc.c`
- Purpose: exercises task-related kfuncs for acquire/release, task lookup by pid/vpid, map storage, and failure suites.
- Important symbols: `open_load_task_kfunc_skel()` seeds current pid into BSS before load; `run_success_test()` attaches one named program and uses `fork()/waitpid()` to trigger hooks; `run_vpid_success_test()` uses `clone(CLONE_NEWPID)` so the child becomes PID 1 in a new namespace and runs test-run-based validation.
- Dependencies: `task_kfunc_success.skel.h`, `task_kfunc_failure.skel.h`, process control APIs, `RUN_TESTS` for failures.
- Integration role: combines attach-based runtime tests and `bpf_prog_test_run`-style namespace-sensitive validation for kfuncs that depend on task identity.
- Risks/study notes: exit-status encoding in `run_vpid_test()` is ad hoc but compact; success depends on BPF-side `bss->err` protocol rather than direct userspace observation.

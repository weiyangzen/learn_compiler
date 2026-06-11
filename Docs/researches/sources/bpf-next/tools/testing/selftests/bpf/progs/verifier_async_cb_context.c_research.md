# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_async_cb_context.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_async_cb_context.c`
Purpose: verifies sleepability rules of async callback contexts for timers, workqueues, and task work. Important symbols: three maps (`timer_map`, `wq_map`, `task_work_map`), callbacks `timer_cb`, `wq_cb`, `task_work_cb`, and paired sleepable/non-sleepable attach programs. Dependencies/integration: uses `bpf_copy_from_user()` as the sleepable helper under test; timer callbacks are expected non-sleepable, workqueue/task-work callbacks sleepable. Risks/study: clear reference for callback-context rules independent of originating program sleepability.

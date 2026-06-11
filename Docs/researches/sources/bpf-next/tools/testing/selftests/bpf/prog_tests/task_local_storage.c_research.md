# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_local_storage.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_local_storage.c`
- Purpose: comprehensive task-local-storage test suite covering syscall enter/exit counters, exit-creds lifetime safety, recursion handling, deadlock avoidance, user-pointer storage, and invalid map/update cases.
- Important symbols: `test_sys_enter_exit()`, `test_exit_creds()`, `test_recursion()`, `test_nodeadlock()`, `test_uptr_basic()/across_pages()/update_failure()/map_failure()`; shared user structs `udata/udata2` and helper `check_udata2()`.
- Dependencies: many skeletons (`task_local_storage`, `exit_creds`, `task_ls_recursion`, `task_storage_nodeadlock`, `task_ls_uptr`, failure skeletons), pidfds, eventfd, mmap, BTF APIs, and helper headers `task_local_storage_helpers.h` / `uptr_test_common.h`.
- Integration role: central validation harness for task storage and user-pointer support, spanning tracing hooks, map semantics, concurrency, and kernel-side pointer sanitization.
- Risks/study notes: several tests rely on system state and timing (`sleep`, `usleep`, repeated `kern_sync_rcu()`); `test_nodeadlock()` temporarily constrains CPU affinity for the whole process; uptr tests explicitly check that user-visible lookups zero out kernel pointer values.

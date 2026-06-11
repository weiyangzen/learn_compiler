# Research: sources/bpf-next/tools/testing/selftests/filesystems/file_stressor.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/file_stressor.c`
Purpose: long-running stress test aimed at file lifetime/reference counting races involving `SLAB_TYPESAFE_BY_RCU`, especially while iterating `/proc/<pid>/fd` during intense open/close churn in other processes.

Important symbols/configuration: inline wrappers for new mount API syscalls; fixture `file_stressor`; setup mounts a tmpfs at `/slab_typesafe_by_rcu`; `TEST_F_TIMEOUT(..., 900 * 2)` forks opener and `getdents64` worker processes per CPU, loops for 15 minutes, then SIGKILLs them.

Dependencies/integration: namespaces, new mount API, `close_range`, raw `SYS_getdents64`, procfs fd directories, and kselftest harness. It is explicitly a stress/regression workload rather than a small deterministic unit test.

Risks/study notes: there are indexing mistakes in child loops: `self->pids_openers[i]` and `self->fd_proc_pid[i]` inside inner loops use the loop variable `i`, shadowing the outer/process index and likely corrupting semantics. Teardown assertions `!WIFEXITED(wstatus) || !WIFSIGNALED(wstatus)` are also odd because they accept many unintended states. High-value file for spotting concurrency-test fragility.

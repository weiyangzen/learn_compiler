# Research: sources/bpf-next/include/linux/kthread.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kthread.h`
- Purpose: comprehensive kernel-thread API covering thread creation/binding/stop/park semantics, worker-thread abstractions, delayed work, and MM/cgroup helpers.
- Important symbols/config: core creation helpers are `kthread_create*()`, `kthread_run*()`, and stop/park predicates. The worker subsystem is built from `struct kthread_worker`, `struct kthread_work`, `struct kthread_delayed_work`, init macros, queue/flush/cancel helpers, and `kthread_worker_fn()`. `tsk_is_kthread()` inspects `PF_KTHREAD` and `worker_private`.
- Integration role: subsystems use simple kthreads for long-lived loops or the worker abstraction for serialized async work without using workqueues. There are also helpers for CPU binding, preferred affinity, temporary MM adoption, and optional blkcg association.
- Risks/study notes: lifecycle semantics matter: `kthread_create*()` creates a stopped task, while `kthread_run*()` also wakes it. The worker API uses raw spinlocks and internal lists; work reuse/cancel races need disciplined handling. Naming restrictions for `kthread_run_on_cpu()`/worker-on-cpu APIs are explicit.

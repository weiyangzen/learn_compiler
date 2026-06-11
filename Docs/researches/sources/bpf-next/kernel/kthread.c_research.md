# Research: sources/bpf-next/kernel/kthread.c

Source group: `group-003918-0971a66dd1ff`
Grouped report: `Docs/researches/groups/group-003918-0971a66dd1ff_research.md`

## `sources/bpf-next/kernel/kthread.c`
Purpose: kernel-thread infrastructure: creation via `kthreadd`, stop/park semantics, CPU binding and preferred affinity, worker-thread APIs, MM borrowing, and blkcg association.

Important symbols/configuration:
- Creation path: `__kthread_create_on_node()`, `kthread_create_on_node()`, `kthread_create_on_cpu()`, `kthreadd()`, `create_kthread()`.
- Per-thread metadata: `struct kthread`, `set_kthread_struct()`, `free_kthread_struct()`.
- Control flow: `kthread_should_stop()`, `kthread_should_park()`, `kthread_park()`, `kthread_unpark()`, `kthread_stop()`, `kthread_complete_and_exit()`.
- Affinity handling: `kthread_bind[_mask]()`, `kthread_affine_preferred()`, `kthreads_update_housekeeping()`, CPUHP callback `kthreads_online_cpu()`.
- Worker API: `kthread_worker_fn()`, `kthread_queue_work()`, delayed work/timer helpers, flush/cancel/destroy helpers, create-worker helpers.
- Address-space borrowing: `kthread_use_mm()` / `kthread_unuse_mm()`.
- Optional blkcg association under `CONFIG_BLK_CGROUP`.

Dependencies:
- Tied to scheduler, completion/waitqueue, CPU hotplug, cpusets/housekeeping, cgroups, mm switching, tracepoints, timers, freezer.

Integration role:
- Foundational generic API used across the kernel for long-lived service threads and serialized worker execution.

Risks:
- Many invariants rely on task inactivity before binding/affinity changes.
- Park/stop logic is subtle around wakeups, task state transitions, and completion ordering.
- Worker cancellation races with delayed timers are explicitly handled with `canceling` counters; misuse can still trigger warnings.
- `kthread_use_mm()` is membarrier/TLB sensitive and must be paired correctly.

Study notes:
- Separate the three layers mentally: raw kthreads, affinity/CPU-hotplug behavior, then `kthread_worker` as a higher-level queued-work abstraction.

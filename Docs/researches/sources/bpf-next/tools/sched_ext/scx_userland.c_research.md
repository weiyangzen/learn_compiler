# Research: sources/bpf-next/tools/sched_ext/scx_userland.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/sched_ext/scx_userland.c`
- Purpose: userspace scheduler implementing a simple vruntime-ordered run queue atop the BPF bridge.
- Important symbols: `struct enqueued_task`, `vruntime_head` list, `tasks` array sized by `/proc/sys/kernel/pid_max`, `batch_size`, `dispatch_batch()`, `drain_enqueued_map()`, `sched_main_loop()`.
- Dependencies: libbpf, pthreads, `sched_setscheduler(SCHED_EXT)`, `mlockall`, queue map FDs from `scx_userland.bpf.skel.h`, shared struct from `scx_userland.h`.
- Integration role: consumes enqueued-task records, maintains ordering in userspace, then feeds selected PIDs back to kernel through the `dispatched` queue.
- Risks: preallocates one `struct enqueued_task` per PID up to `pid_max`, so memory footprint scales with system configuration; linked-list ordering is O(n) per enqueue.
- Study notes: the process self-assigns `SCHED_EXT` so the BPF scheduler can explicitly run it when work is pending; `mlockall()` avoids allocator/locking hazards during scheduling.

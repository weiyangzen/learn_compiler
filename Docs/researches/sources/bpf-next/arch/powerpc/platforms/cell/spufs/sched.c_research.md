# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/sched.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/sched.c`
- Purpose: software scheduler for multiplexing many SPU contexts over finite physical SPUs, including priority queues, time slicing, preemption, load average, node affinity, and gang affinity placement.
- Important symbols: `struct spu_prio_array`; `spu_set_timeslice()`; `spu_bind_context()` / `spu_unbind_context()`; `spu_activate()` / `spu_deactivate()` / `spu_yield()`; `grab_runnable_context()`; `find_victim()`; timer callbacks; scheduler thread `spusched_thread()`.
- Dependencies/config: uses `cbe_spu_info` from `spu_base.c`, both ops tables, tracepoints from `sputrace.h`, procfs for `/proc/spu_loadavg`, and many scheduler/task APIs.
- Integration role: core policy engine for non-`NOSCHED` contexts and still partly involved for `NOSCHED` waiting/binding.
- Risks: heavy concurrency: runqueue spinlock, per-context mutex, per-node list mutex, gang affinity mutexes; affinity logic is complex and can restart searches on races; timer-driven preemption plus kthread scanning all SPUs is old-style and nontrivial to reason about.
- Study notes: separate the three concerns: runqueue mechanics, physical bind/unbind mechanics, and gang affinity placement. The file is much easier after that split.

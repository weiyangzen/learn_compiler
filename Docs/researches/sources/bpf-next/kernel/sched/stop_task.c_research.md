# Research: sources/bpf-next/kernel/sched/stop_task.c

Source group: `group-003935-70fcd4a5fcaa`
Grouped report: `Docs/researches/groups/group-003935-70fcd4a5fcaa_research.md`

## `sources/bpf-next/kernel/sched/stop_task.c`
- Purpose: defines the `stop` scheduling class used by per-CPU stop threads, which outrank all other work.
- Important symbols/configuration:
  - `DEFINE_SCHED_CLASS(stop)` wires the class methods.
  - `select_task_rq_stop()` forces stop tasks to stay on their current CPU.
  - `pick_task_stop()` returns `rq->stop` only when `sched_stop_runnable(rq)` is true.
  - `enqueue_task_stop()/dequeue_task_stop()` only adjust `rq->nr_running`.
  - Multiple operations are forbidden with `BUG()`: yielding, switching to this class, and unexpected priority changes.
- Dependencies: uses `sched.h`, especially `sched_stop_runnable()`, `update_curr_common()`, and `set_cpus_allowed_common`.
- Integration role: provides the highest-priority internal class used by stop-machine / CPU-control paths.
- Risks:
  - The design assumes invariants rather than recovering from misuse; several bad states crash immediately with `BUG()`.
  - Minimal accounting means the class depends on external code not violating its immobility/single-purpose assumptions.
- Study notes:
  - This is intentionally sparse. Compare it against richer classes to see which scheduler hooks are truly mandatory.

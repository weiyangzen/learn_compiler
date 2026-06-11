# Research: sources/bpf-next/tools/tracing/rtla/src/timerlat_u.h

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_u.h`
- Purpose: declares the user-workload control block shared between timerlat core and the user-thread dispatcher.
- Important symbols/config: `struct timerlat_u_params` carries lifecycle flags (`should_run`, `stopped_running`), CPU mask (`cpu_set_t *set`), cgroup target, and optional `struct sched_attr *sched_param`; `timerlat_u_dispatcher(void *data)` is the exported thread entry point.
- Dependencies/integration: depends on `cpu_set_t` and `struct sched_attr` definitions from included system/common headers elsewhere; intended as the bridge between timerlat option parsing and `timerlat_u.c`.
- Risks/study notes: fields are plain ints/pointers with no synchronization primitives, so callers must coordinate visibility/thread safety externally.

# Research: sources/bpf-next/include/linux/torture.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/torture.h`
- Purpose: shared utilities for in-kernel torture-test modules.
- Important symbols: parameter/logging macros (`torture_param`, `TOROUT_*`), CPU online/offline exerciser APIs, `torture_random_state` and RNG helpers, high-resolution sleep helpers, shuffle/stutter/shutdown helpers, init/cleanup lifecycle, kthread creation/stopping wrappers, optional `torture_sched_setaffinity()`.
- Dependencies: threads/cpumasks/spinlocks/completions/debugobjects/hrtimers and various config checks.
- Integration role: RCU/lock torture and similar modules use this as a common harness for randomized delays, CPU hotplug stress, logging, and worker-thread management.
- Risks/study notes: many helpers are test-framework specific and assume module/global state such as `torture_type` and `verbose`; output macros intentionally sleep in verbose mode, which matters if reused in latency-sensitive test paths.

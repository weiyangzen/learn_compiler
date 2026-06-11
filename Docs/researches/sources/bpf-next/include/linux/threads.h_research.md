# Research: sources/bpf-next/include/linux/threads.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/threads.h`
- Purpose: system-wide thread/pid count limits and CPU-count constants.
- Important symbols: `NR_CPUS`, `MIN_THREADS_LEFT_FOR_ROOT`, `PID_MAX_DEFAULT`, `PID_MAX_LIMIT`, `PIDS_PER_CPU_DEFAULT`, `PIDS_PER_CPU_MIN`.
- Dependencies: config options like `CONFIG_NR_CPUS` and `CONFIG_BASE_SMALL`, `PAGE_SIZE`, word size.
- Integration role: shared tunable defaults for pid/thread allocation and static CPU bitmap sizing.
- Risks/study notes: `NR_CPUS` is explicitly for static sizing, not runtime CPU count; pid limits vary with architecture word size and tiny/base-small builds.

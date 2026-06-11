# Research: sources/bpf-next/kernel/sched/stats.c

Source group: `group-003935-70fcd4a5fcaa`
Grouped report: `Docs/researches/groups/group-003935-70fcd4a5fcaa_research.md`

## `sources/bpf-next/kernel/sched/stats.c`
- Purpose: implements wait/sleep/block accounting helpers and `/proc/schedstat` output.
- Important symbols/configuration:
  - Accounting helpers: `__update_stats_wait_start()`, `__update_stats_wait_end()`, `__update_stats_enqueue_sleeper()`.
  - `/proc` ABI version is hardcoded as `SCHEDSTAT_VERSION 17`.
  - `show_schedstat()` emits per-CPU runqueue counters and per-domain load-balance counters.
  - `schedstat_start()/next()/stop()` implement a seq-file iterator where offset `0` is the header and later positions map to online CPUs.
- Dependencies: uses `sched.h`, seq-file/proc helpers, `rq_clock()`, `for_each_domain()`, schedstat macros, tracing, and CPU masks.
- Integration role:
  - Consumes counters maintained across the scheduler and exposes them to userspace.
  - Domain reporting ties directly into topology state built in `topology.c`.
- Risks:
  - Output format is an ABI; field order/version changes must stay synchronized with tools.
  - Iterator semantics depend on `cpu_online_mask`, so hotplug can affect traversal.
  - Wait-time migration handling is special-cased; incorrect `wait_start` preservation would corrupt totals.
- Study notes:
  - The runqueue line is much simpler than the domain lines; study it first.
  - The offset encoding comment is important for understanding the seq iterator.

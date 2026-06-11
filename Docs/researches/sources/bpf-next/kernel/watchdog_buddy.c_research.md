# Research: sources/bpf-next/kernel/watchdog_buddy.c

Source group: `group-003954-b6ff2d998d83`
Grouped report: `Docs/researches/groups/group-003954-b6ff2d998d83_research.md`

## `sources/bpf-next/kernel/watchdog_buddy.c`
- Purpose: alternate hardlockup backend that uses a “buddy CPU” scheme instead of perf NMIs. Each CPU checks the next CPU in a managed cpumask after hrtimer kicks.
- Important symbols/configuration:
  - `watchdog_cpus` tracks CPUs currently participating in buddy-based checks.
  - `watchdog_next_cpu()` finds the next wrapped CPU in `watchdog_cpus`; returns `nr_cpu_ids` when alone.
  - `watchdog_hardlockup_probe()` sets `watchdog_hardlockup_miss_thresh = 3` and reports backend availability.
  - `watchdog_hardlockup_enable()` touches the new CPU and its next buddy before inserting into `watchdog_cpus`, then uses `smp_wmb()` to order touch-before-visibility.
  - `watchdog_hardlockup_disable()` touches the next CPU before removal and uses `smp_wmb()` to order touch-before-removal.
  - `watchdog_buddy_check_hardlockup()` runs on each hrtimer tick, finds the next CPU, pairs with `smp_rmb()`, and calls `watchdog_hardlockup_check(next_cpu, NULL)`.
- Dependencies/integration role:
  - Implements the weak hardlockup backend API declared in `watchdog.c`.
  - Relies on `watchdog_hardlockup_touch_cpu()`, `watchdog_hardlockup_check()`, cpumask iteration, and memory barriers supplied by the generic watchdog layer.
- Risks:
  - Correctness depends on the barrier pairing between enable/disable and the checker path; this is subtle SMP ordering code.
  - The scheme assumes at least one other CPU to watch; a single-member mask disables checking by returning `nr_cpu_ids`.
  - Because it piggybacks on hrtimer progress, timing sensitivity and startup/offline false positives are explicitly mitigated but still the main failure mode to study.
- Study notes:
  - This is small but important as a reference implementation of the backend hooks.
  - Focus on why CPUs are “touched” during membership changes; those comments explain the false-positive model better than the generic file.

# Research: sources/bpf-next/include/linux/tick.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/tick.h`
- Purpose: global tick/nohz/broadcast timer control interface.
- Important symbols: init/suspend/resume hooks, broadcast mode/state enums and helpers, nohz dependency bits/masks, `tick_nohz_*` APIs, `tick_dep_*` wrappers, `tick_nohz_full_cpu()` logic.
- Dependencies: clockevents, irq/context tracking, per-cpu masks, RCU, static keys, sched/task structures; feature surface varies heavily with `CONFIG_GENERIC_CLOCKEVENTS`, `CONFIG_NO_HZ_COMMON`, `CONFIG_NO_HZ_FULL`, hotplug, suspend.
- Integration role: scheduler, idle loop, RCU, perf, and timekeeping code use this header to stop/restart ticks, manage broadcast timers, and declare dependencies that force periodic ticks on full-dynticks CPUs.
- Risks/study notes: many wrappers optimize away via static keys/config guards, so semantic behavior changes drastically by config; dependency APIs are intentionally cheap in off-cases, meaning missed full-nohz checks are a common integration hazard.

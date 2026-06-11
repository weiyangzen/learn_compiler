# Research: sources/bpf-next/drivers/perf/starfive_starlink_pmu.c

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/perf/starfive_starlink_pmu.c`
- Purpose: perf PMU driver for StarFive StarLink interconnect/cache fabric counters.
- Important symbols/config: supports up to 64 logical counter slots, but only 16 programmable event counters plus a dedicated cycle counter at index 63. Event IDs are raw 32-bit `config` values; named sysfs events expose several cache/request metrics.
- Counter model: counters are 64-bit, programmed to half-range (`STARLINK_PMU_COUNTER_MASK >> 1`) to tolerate interrupt latency. Cycle counting uses a dedicated register; other events require writing the event selector per assigned counter.
- Perf integration: per-CPU `starlink_hw_events` tracks assigned events and used counters. `event_init` rejects sampling and per-task usage, rewrites `event->cpu` to a designated CPU from hotplug-managed `cpumask`, and group validation only enforces same-PMU membership and <=16 events.
- Dependencies: platform IRQ/MMIO, CPU PM notifier for save/restore across suspend, CPU hotplug for context migration and IRQ affinity movement, perf sysfs `format/events/cpumask`.
- Risks/study notes: `starlink_pmu_add()` uses `find_first_zero_bit()` on a fixed 16-bit search range but checks `idx < 0`; the real exhaustion condition is `idx >= n_events`, so this is a point to inspect. The IRQ handler rereads overflow status inside the loop for every slot, which is simple but potentially wasteful.

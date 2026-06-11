# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-etm-perf.c

Source group: `group-001902-6cd675dfe77f`
Grouped report: `Docs/researches/groups/group-001902-6cd675dfe77f_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm-perf.c`
- Purpose: implements the CoreSight ETM perf PMU front-end, wiring perf AUX buffers to CoreSight ETM sources and sinks.
- Important symbols: `etm_pmu`, `etm_perf_up`, per-CPU `etm_ctxt`, per-CPU `csdev_src`, `struct etm_event_data`, `etm_setup_aux()`, `etm_event_start()/stop()/pause()`, `etm_addr_filters_validate()/sync()`.
- Configuration surface: exposes PMU `format/`, `sinks/`, and `events/` sysfs groups. `GEN_PMU_FORMAT_ATTR()` fields map perf `attr.config*` bits to ETM options such as `cycacc`, `timestamp`, `retstack`, `sinkid`, and ETMv4-only fields like `contextid*`, `configid`, `preset`, `branch_broadcast`, `cc_threshold`.
- Dependencies: perf AUX APIs, CoreSight path/sink/source ops, CoreSight trace ID allocator, and CoreSight system configuration (`cscfg_*`).
- Integration role: `etm_setup_aux()` resolves sinks/configs, builds per-CPU source→sink paths, allocates one sink buffer, and records the path array in `event_data`. Start/stop code then binds perf handles to those paths and enables/disables the actual ETM source through driver callbacks.
- Concurrency/lifetime design: `event_data` is stored both in perf AUX and in per-CPU `etm_ctxt` because sink IRQ paths may end/clear the perf handle before ETM stop runs. Cleanup is deferred via `schedule_work()` in `etm_free_aux()` so sink buffer/path teardown happens outside IRQ context.
- Risks: some CPUs are silently removed from the session mask if no ETM, no sink, or no AUX pause support exists; tracing may appear partial rather than fully failing. Start/stop paths are race-sensitive around `handle->event`, so sink drivers must keep `update_buffer()` and IRQ closeout consistent.
- Study notes: hashed sink/config IDs are surfaced through sysfs and later matched by perf attributes; address filters are translated from perf generic filters into ETM-specific `etm_filters` and then consumed by ETM3.x/ETM4.x drivers.

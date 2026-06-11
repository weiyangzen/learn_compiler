# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-etm3x-core.c

Source group: `group-001902-6cd675dfe77f`
Grouped report: `Docs/researches/groups/group-001902-6cd675dfe77f_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm3x-core.c`
- Purpose: ETM3.3/3.5/PTM1.x CoreSight source driver, including probe, capability discovery, enable/disable flows, perf hookup, sysfs hookup, hotplug, and runtime PM.
- Important symbols: `etmdrvdata[NR_CPUS]`, hotplug states `hp_online`, `etm_enable_hw()/disable_hw()`, `etm_parse_event_config()`, `etm_enable_perf()`, `etm_enable_sysfs()`, `etm_probe()`.
- Dependencies: AMBA bus, CoreSight framework, perf PMU integration (`etm_perf_symlink()`), trace ID allocator, runtime PM/clock control.
- Integration role: registers a CoreSight source device per CPU, links it into the perf PMU namespace as `cpuN`, and services `source_ops` callbacks invoked by `coresight-etm-perf.c`.
- Configuration logic: `etm_set_default()` seeds a full-trace setup; `etm_parse_event_config()` converts perf bits into ETM3 register programming, including cycle accounting, timestamps, return stack, and kernel/user exclusion via address comparators.
- Hardware bring-up: `etm_init_arch_data()` reads `ETMIDR`, `ETMCCR`, `ETMCCER` and derives comparator/counter/context-ID capacities. Enable/disable sequences carefully manage OS lock, power-up/down bits, programming mode, and claim/disclaim.
- Risks: hotplug and sysfs enablement depend on cross-CPU calls so programming happens on the target CPU while powered. Trace ID release is intentionally delayed for perf and preserved across sysfs sessions until reset, which is subtle but important for decoder stability.
- Study notes: `boot_enable` is a module parameter, not a persistent config store. `etm_disable_perf()` powers down immediately and leaves trace ID release to perf AUX cleanup.

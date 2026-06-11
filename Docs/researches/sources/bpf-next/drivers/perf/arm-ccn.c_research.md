# Research: sources/bpf-next/drivers/perf/arm-ccn.c

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/perf/arm-ccn.c`
Purpose: perf PMU driver for ARM CCN interconnects, supporting standard PMU events plus DT watchpoint-based events on mesh components.

Important symbols/configuration: topology is discovered by scanning CCN regions/components into `struct arm_ccn_component` arrays for nodes and XPs; `struct arm_ccn_dt` owns PMU counters, source bindings, comparison masks, optional hrtimer fallback, CPU affinity, and the `struct pmu`. Event encoding packs node/xp/type/event/port/vc/dir/mask into `attr.config`, with `config1/config2` holding compare values; sysfs exposes `format`, a large `events` catalog, editable `cmp_mask` presets, and `cpumask`. Event allocation reserves both a global DT counter and a per-source PMU event slot or XP watchpoint slot; overflow is handled by IRQ if available or a periodic hrtimer otherwise.

Dependencies: perf core, platform IRQ/MMIO, IDA, hrtimer, CPU hotplug, and CCN hardware register layout.

Integration role: maps complex CCN topology and watchpoint machinery into perf events that userspace can request with structured config fields.

Risks: event semantics are intricate, especially node events that are actually XP watchpoints; CPU context is forcibly pinned to one chosen CPU to fit perf core assumptions; fallback timer polling trades correctness/latency against lack of interrupts; topology and PMU state management rely on many register-field conventions and mutable global event tables populated at module init.

Study notes: understand the config-field packing macros first, then trace `arm_ccn_pmu_event_init()` and `arm_ccn_pmu_event_config()`. This driver is more like a topology-aware event router than a simple counter block wrapper.

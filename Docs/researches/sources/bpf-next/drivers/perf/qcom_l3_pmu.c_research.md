# Research: sources/bpf-next/drivers/perf/qcom_l3_pmu.c

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/perf/qcom_l3_pmu.c`
- Purpose: Qualcomm L3 cache uncore PMU driver for perf. It exposes one PMU per cache slice, so userspace must aggregate per-slice counts for socket-wide views.
- Important symbols/config: `struct l3cache_pmu` holds MMIO base, assigned events, counter bitmap, and designated CPU. Event encoding uses `config[0:7]` for event ID and `config[32]` (`L3_EVENT_LC_BIT`) to request a chained 64-bit counter. `L3_NUM_COUNTERS` is 8.
- Counter model: two `l3cache_event_ops` implementations. Standard 32-bit counters rely on MSB-toggle overflow IRQs; long counters chain even/odd pairs via `L3_M_BC_GANG` and avoid IRQ-based maintenance.
- Perf integration: implements PMU callbacks (`event_init/add/del/start/stop/read`, `pmu_enable/disable`), validates groups to forbid cross-hardware-PMU groups, exports sysfs `format`, named `events`, and `cpumask`, and binds via ACPI `QCOM8081`.
- Dependencies: Linux perf core, ACPI companion lookup, platform IRQ/MMIO APIs, CPU hotplug (`cpuhp_*`) for reader CPU migration, and relaxed MMIO ordering with explicit `wmb()`/`writel()` barriers around enable/disable.
- Risks/study notes: long-counter allocation uses bitmap regions of order 1, so fragmentation matters; only `events[idx]` is populated for chained counters, so IRQ paths assume long counters never generate interrupts; designated-CPU enforcement is essential because perf core otherwise assumes per-CPU ownership semantics that do not fit this shared uncore PMU.

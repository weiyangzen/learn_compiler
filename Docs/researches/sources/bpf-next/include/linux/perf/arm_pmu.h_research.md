# Research: sources/bpf-next/include/linux/perf/arm_pmu.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/perf/arm_pmu.h`
- Architecture-side interface for ARM PMU drivers built on the generic perf core.
- Important symbols are `ARMPMU_MAX_HWEVENTS`, PMU event flag bits, unsupported-event map initializers, `struct pmu_hw_events`, `struct arm_pmu`, probe helpers/macros, ACPI/KVM hooks, and sysfs format helpers.
- Dependencies include `linux/perf_event.h`, IRQs, platform devices, sysfs, and ARM CPU type headers.
- Integration role: concrete PMU drivers populate the `arm_pmu` callbacks for counter management, event mapping, IRQ handling, filters, and sysfs exposure, then register with perf.
- Risks and study notes: counter-count assumptions differ between 32-bit ARM and newer arm64 PMU revisions. `attr_groups` must be NULL-terminated. Per-CPU IRQ setups and `supported_cpus` masks are central to correctness.

# Research: sources/bpf-next/drivers/perf/arm_pmuv3.c

Source group: `group-002969-bba9da7bb979`
Grouped report: `Docs/researches/groups/group-002969-bba9da7bb979_research.md`

## `sources/bpf-next/drivers/perf/arm_pmuv3.c`
- Purpose: ARMv8/ARMv9 PMUv3 backend. It defines architectural and implementation-specific event maps, sysfs ABI (`events`, `format`, `caps`), raw counter programming, overflow IRQ handling, branch record integration, user counter access, and PMU probing/registration.
- Important symbols/config: `armv8_pmuv3_perf_map` plus CPU-specific cache maps; format fields expose `event`, `long`, `rdpmc`, `threshold_*`; `armv8pmu_event_is_chained()` models 64-bit events on pre-PMUv3p5 hardware; `armv8pmu_set_event_filter()` builds EL filtering and threshold bits into `config_base`; `armv8pmu_handle_irq()` stops PMU, services overflows, saves BRBE data, and restarts.
- Dependencies/integration: plugs into generic `arm_pmu` callbacks via `armv8_pmu_init()`; depends on low-level PMU sysregs, KVM hooks (`kvm_set_pmu_events`, `kvm_set_pmuserenr`, `kvm_vcpu_pmu_resync_el0`), BRBE helpers from `arm_brbe.h`, ACPI probe path via `arm_pmu_acpi_probe()`, and sysctl `kernel/perf_user_access`.
- Risks/study notes: counter allocation rules are dense, especially cycle/instruction dedicated counters, chained events, and user-readable counters; long-counter “bias” logic is easy to misread but critical for 32-bit overflow semantics on 64-bit hardware; `arch_perf_update_userpage()` only enables time conversion when `sched_clock` is backed by `arch_timer_read_counter`, so user ABI depends on timekeeping backend.

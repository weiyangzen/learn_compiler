# Research: sources/bpf-next/drivers/perf/arm_pmu.c

Source group: `group-002969-bba9da7bb979`
Grouped report: `Docs/researches/groups/group-002969-bba9da7bb979_research.md`

## `sources/bpf-next/drivers/perf/arm_pmu.c`
- Purpose: common ARM perf PMU core. It owns generic event mapping, period management, perf `pmu` callbacks (`event_init/add/del/start/stop/read`), IRQ/NMI request/free logic, CPU hotplug hooks, and CPU power-management save/restore.
- Important symbols/config: `struct pmu_irq_ops` abstracts normal IRQ vs NMI vs percpu IRQ/NMI handling; `arm_pmu_event_max_period()` derives counter width from `event->hw.flags`; `armpmu_map_event()` dispatches hardware/cache/raw mappings; `armpmu_event_set_period()` and `armpmu_event_update()` implement overflow-safe accounting; `validate_group()` simulates allocation with a fake `used_mask`.
- Dependencies/integration: backends fill `struct arm_pmu` callbacks such as `map_event`, `read_counter`, `write_counter`, `get_event_idx`, `handle_irq`, `reset`; this file registers hotplug state `CPUHP_AP_PERF_ARM_STARTING`, optional `CPU_PM` notifier handling, exports sysfs `cpus`, and ends in `armpmu_register()` calling `perf_pmu_register()` and `kvm_host_pmu_init()`.
- Risks/study notes: correctness depends on backend counter-width flags and `get_event_idx()` constraints; heterogeneous CPU filtering is enforced late for task-bound events (`armpmu_add()`); IRQ sharing/percpu freeing is subtle (`armpmu_count_irq_users()`); `has_nmi` is global, so mixed IRQ/NMI environments are summarized only as “using NMIs”.

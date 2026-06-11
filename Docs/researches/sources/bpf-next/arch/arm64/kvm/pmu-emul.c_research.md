# Research: sources/bpf-next/arch/arm64/kvm/pmu-emul.c

Source group: `group-000739-10556196d780`
Grouped report: `Docs/researches/groups/group-000739-10556196d780_research.md`

## `sources/bpf-next/arch/arm64/kvm/pmu-emul.c`
Purpose: PMUv3 guest emulation backed by host perf events, including overflow delivery, event filtering, nested EL2 counter partitioning, and PMU device attributes.

Important symbols/configuration:
- Host PMU registry: `arm_pmus`, `kvm_host_pmu_init()`, `kvm_pmu_probe_armpmu()`.
- Counter model: `kvm_pmu_create_perf_event()`, `kvm_pmu_release_perf_event()`, `kvm_pmu_get_pmc_value()`, `kvm_pmu_set_pmc_value()`.
- Overflow/chaining: `kvm_pmu_perf_overflow()`, `kvm_pmu_counter_increment()`, `compute_period()`.
- Nested support: `kvm_pmu_hyp_counter_mask()`, `kvm_pmu_counter_is_hyp()`, `kvm_pmu_accessible_counter_mask()`, `kvm_pmu_nested_transition()`.
- User ABI/config: `kvm_arm_pmu_v3_set_attr()/get_attr()/has_attr()`, PMU filter bitmap, PMU selection, number-of-counters control.

Dependencies/integration:
- Relies on perf core, `struct arm_pmu`, vgic injection, KVM sysreg state, and `pmu.c` EL0 filter restore helpers.
- Updates `run->s.regs.device_irq_level` when userspace irqchip is used.

Risks:
- Event handling differs for AArch32, 32-bit writable counter halves, chained counters, and 64-bit overflow modes.
- Heterogeneous PMU selection has compatibility baggage called out in comments.
- Overflow can occur in NMI context, requiring `irq_work`.

Study notes:
- Best read as: counter state model, perf event binding, overflow path, then user-facing PMU device attributes.
- `kvm_vcpu_read_pmcr()` and `MDCR_EL2.HPMN/HPME/HPMD` are central to nested visibility rules.

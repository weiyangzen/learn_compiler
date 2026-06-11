# Research: sources/bpf-next/arch/arm64/kvm/pmu.c

Source group: `group-000739-10556196d780`
Grouped report: `Docs/researches/groups/group-000739-10556196d780_research.md`

## `sources/bpf-next/arch/arm64/kvm/pmu.c`
Purpose: low-level PMU context mediation for VHE, mainly EL0 counting filter flips and `PMUSERENR_EL0` host-state preservation.

Important symbols/configuration:
- Per-CPU tracking: `DEFINE_PER_CPU(struct kvm_pmu_events, kvm_pmu_events)`.
- Switch criteria: `kvm_pmu_switch_needed()`.
- Tracking API: `kvm_set_pmu_events()`, `kvm_clr_pmu_events()`.
- Direct PMEVTYPER access helpers: `kvm_vcpu_pmu_read_evtype_direct()`, `kvm_vcpu_pmu_write_evtype_direct()`.
- Restore paths: `kvm_vcpu_pmu_restore_guest()`, `kvm_vcpu_pmu_restore_host()`.
- Host EL0 register handling: `kvm_set_pmuserenr()`, `kvm_vcpu_pmu_resync_el0()`.

Dependencies/integration:
- Consumed by the PMU emulation layer and vCPU load/put/sysreg paths.
- Only meaningful when PMUv3 exists and VHE is enabled.

Risks:
- Preemption handling matters because some callers are preemptible while directly touching PMU filter registers.
- Logic assumes guest/host distinction is representable by flipping `EXCLUDE_EL0` on tracked events.

Study notes:
- Small file, but it explains why PMU emulation needs separate host/guest EL0 filter repair on VHE systems.

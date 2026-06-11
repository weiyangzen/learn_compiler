# Research: sources/bpf-next/include/kvm/arm_pmu.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/kvm/arm_pmu.h`
- Purpose: KVM/arm PMU virtualization API, with full interfaces when PMU and KVM support exist and stubs otherwise.
- Important symbols/configuration: active build defines `struct kvm_pmc`, `struct kvm_pmu_events`, `struct kvm_pmu`, `struct arm_pmu_entry`; key helpers/macros include `kvm_arm_pmu_irq_initialized()`, `kvm_vcpu_has_pmu()`, and `kvm_pmu_update_vcpu_events()`; fallback build provides inert inline stubs or `-ENXIO/-ENODEV`.
- Dependencies/integration: gated on both `CONFIG_HW_PERF_EVENTS` and `CONFIG_KVM`; integrates perf events, irq_work, guest feature flags, and vCPU PMU state in `vcpu->arch.pmu`.
- Risks: consumers must handle both compiled-out and runtime-disabled cases; `kvm_pmu_update_vcpu_events()` only updates on non-VHE systems with PMUv3 support, so event visibility differs by host mode.
- Study notes: this header is a good example of Linux feature gating preserving a stable call surface for higher-level KVM code.

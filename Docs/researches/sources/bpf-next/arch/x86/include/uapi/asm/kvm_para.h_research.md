# Research: sources/bpf-next/arch/x86/include/uapi/asm/kvm_para.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/kvm_para.h`
Purpose: paravirtual KVM guest ABI definitions: CPUID leaves, MSRs, steal-time, async PF, MMU ops, PV EOI, migration control. Important symbols: `KVM_CPUID_SIGNATURE`, `KVM_FEATURE_*`, `MSR_KVM_*`, `struct kvm_steal_time`, `struct kvm_mmu_op_*`, `struct kvm_vcpu_pv_apf_data`. Dependencies/integration: consumed by guest kernels and paravirt libraries, not by VMM control plane directly. Risks/study notes: CPUID feature bits must gate MSR/hypercall use; some facilities have legacy and “_NEW” MSRs.

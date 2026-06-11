# Research: sources/bpf-next/arch/loongarch/kvm/vm.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/kvm/vm.c`
- Purpose: VM-level LoongArch KVM setup and capability exposure: VM stats, feature discovery, VM init/destroy, extension reporting, VM device attributes, and irqchip presence checks.
- Important symbols: `kvm_vm_init_features()` populates `kvm->arch.kvm_features` and default PV feature bits; `kvm_arch_init_vm()` allocates guest page tables and phyid map; `kvm_vm_ioctl_check_extension()` and `kvm_arch_vm_ioctl()` expose the userspace feature surface.
- Dependencies/integration: depends on MMU setup (`kvm_pgd_alloc`, `kvm_init_vmcs`), LoongArch feature flags (`cpu_has_*`), and irqchip subcomponents (`ipi`, `eiointc`, `pch_pic`).
- Risks/study notes: feature exposure is host-dependent and partially derived from live CSRs (`CSR_GCFG_GPMP` for PMU); `KVM_CREATE_IRQCHIP` is accepted trivially here, so actual in-kernel irqchip readiness is gated elsewhere by `kvm_arch_irqchip_in_kernel()`.

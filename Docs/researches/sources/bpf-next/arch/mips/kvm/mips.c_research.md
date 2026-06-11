# Research: sources/bpf-next/arch/mips/kvm/mips.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/mips.c`
- Purpose: main MIPS KVM arch implementation: VM/VCPU lifecycle, guest run loop, exit dispatch, register ioctls, stats descriptors, aux FPU/MSA state management, and init/teardown.
- Important symbols/config: stats headers/descriptors; `kvm_arch_init_vm()/destroy_vm()`, `kvm_arch_vcpu_create()/destroy()/ioctl_run()`, `__kvm_mips_handle_exit()`, register list/get/set helpers, capability enabling (`KVM_CAP_MIPS_FPU`, `KVM_CAP_MIPS_MSA`), aux-state functions `kvm_own_fpu()/own_msa()/drop_fpu()/lose_fpu()`, init via `kvm_mips_init()`.
- Dependencies/integration: orchestrates `kvm_mips_callbacks`, dynamically generated entry code from `entry.c`, MMU helpers from `mmu.c`, timer helpers from `emulate.c`, tracepoints from `trace.h`, assembly save/restore from `fpu.S`/`msa.S`, and die notifier workaround for FCSR/MSACSR restore exceptions.
- Risks/study notes: this is the central policy file. High-risk areas are exit-code handling, guest/host mode transitions, VCPU mode memory barriers, aux-state ownership flags, and the extensive one-reg ABI. Loongson-specific IRQ map overrides are localized here.

# Research: sources/bpf-next/arch/x86/include/asm/kvm_vcpu_regs.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/kvm_vcpu_regs.h`
- Purpose: defines the canonical numeric indices for general-purpose vCPU register arrays.
- Key symbols/config: `__VCPU_REGS_RAX..RDI`, and `R8..R15` on `CONFIG_X86_64`.
- Dependencies/integration: consumed by `enum kvm_reg` in `kvm_host.h` and any code indexing `vcpu->arch.regs[]`.
- Risks: order/layout is ABI-like within kernel KVM code; changing values would silently corrupt register mapping.
- Study notes: pairs directly with `struct kvm_vcpu_arch.regs[NR_VCPU_REGS]`.

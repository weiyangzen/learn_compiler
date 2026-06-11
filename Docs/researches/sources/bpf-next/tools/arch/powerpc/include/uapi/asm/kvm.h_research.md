# Research: sources/bpf-next/tools/arch/powerpc/include/uapi/asm/kvm.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/powerpc/include/uapi/asm/kvm.h`
- Purpose: extensive powerpc KVM UAPI mirror covering register sets, `kvm_sregs` variants, debug state, one-reg IDs, device groups (XICS/XIVE/MPIC), TCE/RMA/HTAB/MMU structures, and many PPC-specific capabilities.
- Important symbols and deps: `struct kvm_regs`, `struct kvm_sregs`, `KVM_SREGS_E_*` feature bits, many `KVM_REG_PPC_*` one-reg IDs including TM state, interrupt controller device groups, and MMU/CPU-characterization structs.
- Integration/risk/study notes: this is a large ABI header with multiple historical layers. The `kvm_sregs` union and feature-bit gating are the key study points because they control which subfields are valid and writable.

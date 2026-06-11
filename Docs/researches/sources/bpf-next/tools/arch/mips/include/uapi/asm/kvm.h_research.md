# Research: sources/bpf-next/tools/arch/mips/include/uapi/asm/kvm.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/mips/include/uapi/asm/kvm.h`
- Purpose: MIPS KVM UAPI definitions for vCPU regs, CP0/KVM/FPU register-ID encoding, timer control registers, and debug/interrupt structures.
- Important symbols and deps: `struct kvm_regs`, `KVM_REG_MIPS_*` namespaces, `KVM_REG_MIPS_COUNT_*`, FPU/MSA register macros, `struct kvm_debug_exit_arch`, `struct kvm_mips_interrupt`.
- Integration/risk/study notes: one-reg ID layout is heavily bit-encoded; userspace must follow the documented split by register set/subset. Timer freeze/resume semantics in `COUNT_CTL` are stateful and easy to misuse.

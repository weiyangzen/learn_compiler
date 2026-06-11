# Research: sources/bpf-next/tools/arch/arm64/include/uapi/asm/kvm.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/arm64/include/uapi/asm/kvm.h`
- Purpose: arm64 KVM UAPI mirror for tools/userspace, defining vCPU register layouts, target IDs, device groups, register-ID encoding, timer/fw pseudo-registers, SVE register numbering, VGIC control constants, PMU filters, PSCI exposure, and SMCCC filtering structures.
- Important symbols and deps: `struct kvm_regs`, `struct kvm_vcpu_init`, `ARM64_SYS_REG(...)`, `KVM_REG_ARM_*`, `KVM_REG_ARM64_SVE_*`, VGIC constants, `struct kvm_vcpu_events`, `struct kvm_smccc_filter`, and feature-ID mask-range structures. It depends on Linux types plus arm64 ptrace/SVE context definitions.
- Integration/risk/study notes: this is ABI surface, so enum/order/value stability is critical. The comment on swapped virtual-timer register definitions is especially important: callers must use these exact macros, not recomputed encodings.

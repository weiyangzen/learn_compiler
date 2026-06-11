# Research: sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_vector.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_vector.h`
Declares KVM vector save/restore/reset/allocation APIs and provides thin inline wrappers around generic vector state helpers when `CONFIG_RISCV_ISA_V` is enabled, otherwise no-op stubs. It is the vector-state analogue of the FP header and depends on matching ISA exposure to actual save area allocation.

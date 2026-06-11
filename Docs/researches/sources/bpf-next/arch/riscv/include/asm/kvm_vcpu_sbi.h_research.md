# Research: sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_sbi.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_sbi.h`
Defines KVM’s SBI emulation framework: extension status enum, return struct, extension descriptor with handlers/init/reset/state-reg hooks, and declarations for all supported SBI extensions. Integration spans guest ecall handling, reset, register ioctls, PMU/fwft/vendor extensions, and userspace exits; the key study point is that handlers return Linux error codes while the wrapper translates to SBI semantics.

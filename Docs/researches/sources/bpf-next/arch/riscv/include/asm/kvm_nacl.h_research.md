# Research: sources/bpf-next/arch/riscv/include/asm/kvm_nacl.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kvm_nacl.h`
Defines KVM’s NACL/SBI shared-memory interface, availability static keys, per-CPU shmem state, helper macros for scratch/CSR access, and hfence command encoding. This is a low-level virtualization transport contract with significant binary/endianness sensitivity; study focus should be shmem layout offsets, dirty-bitmap CSR writes, and the many static-branch mediated fallbacks to native CSR ops.

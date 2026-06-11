# Research: sources/bpf-next/arch/riscv/include/asm/kvm_vmid.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kvm_vmid.h`
Defines the guest-stage VMID state and APIs for detecting VMID width, initializing/updating VMIDs, and handling version rollover. This is MMU/TLB coordination state where lockless reads and versioning semantics matter.

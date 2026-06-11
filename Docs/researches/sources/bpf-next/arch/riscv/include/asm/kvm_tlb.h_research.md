# Research: sources/bpf-next/arch/riscv/include/asm/kvm_tlb.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kvm_tlb.h`
Declares KVM hypervisor fence request types, queued hfence record layout, and local/remote TLB and fence-i processing APIs. Integration is between MMU updates and VCPU request processing; the main risk is keeping `order`, `addr`, `size`, `asid`, and `vmid` semantics coherent across queueing and execution.

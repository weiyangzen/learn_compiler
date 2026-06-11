# Research: sources/bpf-next/arch/arm64/include/asm/kvm_pgtable.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_pgtable.h`
- Purpose: generic-ish arm64 KVM page-table API for hyp stage-1 and guest stage-2 mappings, including PTE format helpers, walk API, MM callbacks, and mapping/protection operations.
- Key symbols/config: PTE bit definitions (`KVM_PTE_*`), LPA2-aware address encode/decode, `struct kvm_pgtable_mm_ops`, `enum kvm_pgtable_prot`, `enum kvm_pgtable_walk_flags`, `struct kvm_pgtable`, and the full map/unmap/relax/young/walk API surface.
- Integration/risk/study: depends on `kvm_host.h`; this is the abstraction layer underlying both host hyp mappings and guest stage-2 tables, and the major study points are LPA2 handling, shared-walk rules, and break-before-make/TLB/cache semantics.

# Research: sources/bpf-next/arch/powerpc/include/asm/mmu_context.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/mmu_context.h`
MMU context management interface for PPC processes and, indirectly, copro/KVM invalidation behavior. It declares context init/destroy/switch APIs, SPAPR TCE/IOMMU mm helpers, Book3S-64 radix/hash switch logic, extended-context allocation, active CPU/copro/VAS window accounting, nested-radix invalidation hooks, `switch_mm()` wrappers, and pkey-related VMA access helpers. Integration role is tying process address-space context lifecycle to PPC MMU hardware, IOMMU, pkeys, and KVM/nest-MMU flushing. Risk/study note: this header mixes normal task MM switching with specialized copro/nested invalidation rules, so reference-count and flush ordering bugs are a real hazard.

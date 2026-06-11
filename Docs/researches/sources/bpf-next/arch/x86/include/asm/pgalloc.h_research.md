# Research: sources/bpf-next/arch/x86/include/asm/pgalloc.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pgalloc.h`
Declares/implements page-table allocation/population helpers across levels, including PTI-aware `pgd_allocation_order()` and paravirt allocation hooks. Depends on MM core types, `cpu_feature_enabled(X86_FEATURE_PTI)`, paravirt, and page-table setters. Integration role: connects generic page-table allocation to x86-specific hierarchy depth and paravirt notifications. Risk: safe populate helpers assume no TLB-visible semantic change; callers must distinguish ordinary `set_p*` from `set_p*_safe`.

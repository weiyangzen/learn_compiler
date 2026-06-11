# Research: sources/bpf-next/arch/x86/include/asm/pgtable.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pgtable.h`
Primary x86 page-table API header. It ties together native/paravirt setters, PTE/PMD/PUD flag helpers, shadow-stack-safe dirty/write transitions, present/protnone logic, access checks with PKRU, swap soft-dirty/UFFD bits, PTI helpers, `clone_pgd_range()`, TLB-facing get-and-clear/set-access hooks, and page-table debugging/checking entry points. Dependencies span mem encryption, PKRU, fixmap, page_table_check, KNL erratum masks, PTI, THP, NUMA balancing, SGX, Xen PV, and more. Integration role: the main architecture contract consumed by generic MM. Risks: many helpers encode security semantics (shadow stack, PKRU, L1TF, PROT_NONE inversion, PTI cloning); seemingly small flag changes can alter correctness or mitigation behavior.

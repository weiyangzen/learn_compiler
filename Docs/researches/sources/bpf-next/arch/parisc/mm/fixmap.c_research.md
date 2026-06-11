# Research: sources/bpf-next/arch/parisc/mm/fixmap.c

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/mm/fixmap.c`
- Purpose: provides parisc implementations of fixed virtual mapping setup and teardown.
- Key symbols/deps: exports `set_fixmap()` and `clear_fixmap()`; depends on page-table walkers (`pgd_offset_k`, `p4d_offset`, `pud_offset`, `pmd_offset`, `pte_offset_kernel`), `PAGE_KERNEL_RWX`, `virt_to_kpte`, and `flush_tlb_kernel_range`.
- Integration/risks/study notes: this is low-level MM plumbing used by kernel fixed-address mappings; it writes PTEs directly and always flushes the kernel TLB for the affected page, so permission choice (`PAGE_KERNEL_RWX`) and synchronization assumptions matter.

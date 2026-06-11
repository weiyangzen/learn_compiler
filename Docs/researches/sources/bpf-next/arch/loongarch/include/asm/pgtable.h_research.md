# Research: sources/bpf-next/arch/loongarch/include/asm/pgtable.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/pgtable.h`
- Purpose/keys: full page-table API and geometry, invalid-table sentinel scheme, swap entry encoding, PTE/PMD mutation helpers, THP support, vmalloc/vmemmap ranges, and TLB update hooks.
- Deps/role: central integration layer between generic Linux MM and LoongArch paging/TLB hardware, relying on `page.h`, `pgtable-bits.h`, fixmap/sparsemem, and arch TLB updater `__update_tlb()`.
- Risks/notes: many invariants depend on invalid table addresses rather than explicit valid bits; THP/global-bit handling and swap encoding are ABI-critical. Virtual layout formulas depend on `cpu_vabits`, KASAN, KFENCE, and page-table level config.

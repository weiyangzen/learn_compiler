# Research: sources/bpf-next/arch/loongarch/include/asm/pgalloc.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/pgalloc.h`
- Purpose/keys: page-table allocation/population helpers for pmd/pud/p4d/pte, TLB-free hooks, and `pagetable_init()`/`populate_kernel_pte()` declarations.
- Deps/role: plugs LoongArch page-table object construction into generic MM allocation flows, including `ptdesc` constructors and initial invalid-table setup.
- Risks/notes: constructor symmetry matters for memory-accounting and debug features; kernel/user population paths differ by whether they receive raw `pte_t *` or `pgtable_t`.

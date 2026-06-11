# Research: sources/bpf-next/arch/x86/include/asm/sparsemem.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/sparsemem.h`
- Defines x86 `SECTION_SIZE_BITS` and `MAX_PHYSMEM_BITS` for sparse memory, with distinctions for PAE and 5-level paging.
- Integration role is memory model sizing. Risk: `MAX_PHYSMEM_BITS` on 64-bit depends on runtime `pgtable_l5_enabled()`, so study both compile-time and runtime dimensions.

# Research: sources/bpf-next/arch/powerpc/mm/book3s64/Makefile

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/Makefile`
Defines the 64-bit Book3S MMU object graph. `CONFIG_PPC_64S_HASH_MMU` pulls in hash-specific pieces (`hash_pgtable.o`, `hash_utils.o`, `hash_tlb.o`, `slb.o`, `slice.o`, plus optional `hash_native.o`, `hash_4k.o`, `hash_64k.o`, `hash_hugepage.o`, `subpage_prot.o`); radix builds pull in `radix_pgtable.o`, `radix_tlb.o`, and optionally `radix_hugetlbpage.o`. Tooling-related details matter here: `slb.o` drops ftrace/KCOV instrumentation, and several files disable KASAN because parts execute in real mode or other sanitizer-hostile contexts.

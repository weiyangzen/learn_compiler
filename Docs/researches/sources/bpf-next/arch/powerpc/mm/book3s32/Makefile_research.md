# Research: sources/bpf-next/arch/powerpc/mm/book3s32/Makefile

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s32/Makefile`
Book3S/32 MM sub-build rules. It disables KASAN sanitization for `mmu.o`, conditionally adds `-DDISABLE_BRANCH_PROFILING`, always builds `mmu.o` and `mmu_context.o`, and selects low-level MMU backends (`nohash_low.o`, `hash_low.o`, `tlb.o`, `kuap.o`) based on config. Study note: this file shows where per-platform MMU implementation splits occur.

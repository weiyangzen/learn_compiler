# Research: sources/bpf-next/arch/powerpc/mm/nohash/Makefile

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/nohash/Makefile`
Build manifest for nohash MMU support. It always builds context/TLB/KUAP core objects, then selects platform-specific implementations with `CONFIG_PPC_BOOK3E_64`, `CONFIG_44x`, `CONFIG_PPC_8xx`, `CONFIG_PPC_E500`, and `CONFIG_RANDOMIZE_BASE`; hugepage support only adds `e500_hugetlbpage.o` when both `CONFIG_HUGETLB_PAGE` and `CONFIG_PPC_E500` are enabled.

Integration role is purely composition and instrumentation control. `KCOV_INSTRUMENT_tlb.o := n` and `KCOV_INSTRUMENT_e500.o := n` are noteworthy because they explicitly keep sensitive MMU/TLB paths uninstrumented to preserve bootability.

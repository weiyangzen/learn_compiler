# Research: sources/bpf-next/arch/powerpc/kernel/dma-swiotlb.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/dma-swiotlb.c`
- Purpose: minimal swiotlb enablement policy for PowerPC.
- Important symbols: globals `ppc_swiotlb_enable`, `ppc_swiotlb_flags`, `swiotlb_detect_4g()`, `check_swiotlb_enabled()`.
- Dependencies: `memblock_end_of_DRAM()`, generic swiotlb init/exit/info helpers.
- Integration role: turns swiotlb on automatically when RAM extends above 4 GiB and finalizes the decision at `subsys_initcall` time.
- Risks/study notes: heuristic is simple and architecture-wide; any platform needing swiotlb for reasons other than >4 GiB RAM must set the enable flag elsewhere.

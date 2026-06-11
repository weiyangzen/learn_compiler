# Research: sources/bpf-next/arch/powerpc/platforms/pseries/svm.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/svm.c`
- Purpose: secure-VM platform support for pSeries guests, mainly DMA/SWIOTLB handling and memory share/unshare helpers.
- Key symbols/config: `init_svm()` forces SWIOTLB usage and shares the SWIOTLB buffer with the host for secure guests; `set_memory_encrypted()` / `set_memory_decrypted()` translate kernel virtual ranges to ultravisor share-state operations; `dtl_cache_ctor()` shares dispatch-trace-log pages once.
- Dependencies/integration/risk: depends on secure-guest detection, ultravisor APIs, SWIOTLB internals, and DTL allocation hooks from `setup.c`. Main constraints are page alignment and page-tracking for shared DTL buffers.

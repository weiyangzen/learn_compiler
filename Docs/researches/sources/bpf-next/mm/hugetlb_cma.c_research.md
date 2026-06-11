# Research: sources/bpf-next/mm/hugetlb_cma.c

Source group: `group-004000-3b3fdab236c8`
Grouped report: `Docs/researches/groups/group-004000-3b3fdab236c8_research.md`

## `sources/bpf-next/mm/hugetlb_cma.c`
- Purpose: optional CMA-backed allocation path for HugeTLB, mainly for gigantic pages that buddy/runtime allocation may not support well.
- Important symbols/state: per-node `hugetlb_cma[]`, boot-time size config `hugetlb_cma_size_in_node[]`, global `hugetlb_cma_size`, and `hugetlb_cma_only` policy flag.
- Dependencies: CMA APIs (`cma_alloc_frozen_compound`, `cma_reserve_early`, `cma_declare_contiguous_multi`), bootmem node discovery from hugetlb core, and architecture hook `arch_hugetlb_cma_order()`.
- Integration role: hugetlb core uses this file for frozen folio allocation/free, boot-time gigantic page reservation, and policy decisions such as “CMA only” vs fallback to contiguous allocator/buddy paths.
- Risks: boot-time parsing permits per-node sizes and global sizes, so validation is important; unsupported architectures silently disable the feature via `arch_hugetlb_cma_order()==0`; exclusive CMA mode materially changes boot/runtime allocation behavior for gigantic hstates.
- Study notes: separate the three phases: command-line parse, CMA region reservation in `hugetlb_cma_reserve()`, and runtime allocation/free helpers. The code assumes CMA is primarily for gigantic pages.

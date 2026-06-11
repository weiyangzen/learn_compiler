# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/hugetlb-e500.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/hugetlb-e500.h`
- Purpose: Book3E/e500 hugepage helpers.
- Important symbols/config: hugepage size validation (`shift` must be power-of-4 aligned by comment/bit test), `flush_hugetlb_page`, and `arch_make_huge_pte()` which encodes page size in `_PAGE_PSIZE_MSK`.
- Dependencies/integration: depends on e500 PTE page-size encoding from `pte-e500.h`; used by hugetlb code on non-hash e500 platforms.
- Risks/study notes: the shift validity check is intentionally simple and architecture-specific; hugepage size is encoded by subtracting `_PAGE_PSIZE_SHIFT_OFFSET`.

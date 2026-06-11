# Research: sources/bpf-next/tools/testing/selftests/mm/hugetlb-madvise.c

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/hugetlb-madvise.c`
- Purpose: functional coverage for `MADV_DONTNEED` and `MADV_REMOVE` on hugetlb anonymous and file-backed mappings, with accounting against free huge pages.
- Important symbols/config: `validate_free_pages()` macro checks global hugetlb pool deltas; `write_fault_pages()` / `read_fault_pages()` force population; tests cover invalid ranges, alignment rules, anonymous/private/shared hugetlb mappings, and hole-punch interactions.
- Dependencies: `vm_util.h` for hugepage size and free-page accounting; `kselftest.h`; memfd hugetlb; `fallocate`.
- Integration role: validates hugetlb-specific reclaim/removal behavior and documents current quirks where private pages may also be freed by hole punch / `MADV_REMOVE`.
- Risks: assumes a stable global free hugepage count and enough reserve; several expectations intentionally codify historical-but-“not correct” behavior.
- Study notes: the most valuable part is the distinction between private vs shared hugetlb file mappings and how accounting changes after reads, writes, `MADV_DONTNEED`, and hole punch.

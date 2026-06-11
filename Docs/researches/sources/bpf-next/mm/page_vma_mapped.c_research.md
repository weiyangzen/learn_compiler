# Research: sources/bpf-next/mm/page_vma_mapped.c

Source group: `group-004014-8806461145c3`
Grouped report: `Docs/researches/groups/group-004014-8806461145c3_research.md`

## `sources/bpf-next/mm/page_vma_mapped.c`
- **Purpose:** Reverse-mapping helper that walks a single VMA to find whether a PFN range is mapped there, including THP, hugetlb, migration, and device-private cases.
- **Important symbols/config:** `page_vma_mapped_walk()` is the main iterator; `map_pte()` resolves and optionally locks PTE tables; `check_pte()` / `check_pmd()` validate overlap between the searched PFN range and the encountered entry; `PVMW_SYNC`, `PVMW_MIGRATION`, and `PVMW_PGTABLE_CROSSED` govern behavior.
- **Dependencies:** Uses page-table walkers, hugetlb helpers, rmap-facing `page_vma_mapped_walk` state, `softleaf_*` helpers for migration/device-private entries, and THP suitability helpers.
- **Integration role:** Provides a precise-enough per-VMA probe used by rmap and memory-failure style code to inspect actual mappings without scanning unrelated VMAs.
- **Risks:** Concurrency handling is subtle: PMDs may split under the walker, locks may need to be reacquired, and non-sync mode intentionally avoids stricter lookup; device-private mappings are treated like valid mappings even though they are encoded as special swap entries.
- **Study notes:** The iterator can return PMD-mapped THPs with `pmd` set and `pte == NULL`, or hugetlb mappings with `pte` filled regardless of actual hardware level; callers must use `page_vma_mapped_walk_done()` for cleanup.

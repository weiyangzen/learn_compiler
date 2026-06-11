# Research: sources/bpf-next/tools/testing/selftests/mm/uffd-wp-mremap.c

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/uffd-wp-mremap.c`
- Purpose: verifies that `uffd-wp` state is cleared after `mremap()` when `UFFD_FEATURE_EVENT_REMAP` is not involved, across base pages, THP-sized folios, swapped pages, and hugetlb.
- Important symbols/config: `detect_thp_sizes()`, `mmap_aligned()`, `alloc_one_folio()`, `check_uffd_wp_state()`, `range_is_swapped()`, and `test_one_folio()`; `testcases[]` drives the matrix of page size/private/swap/hugetlb combinations.
- Dependencies/integration: depends on `thp_settings.h`, pagemap helpers from `vm_util`, and UFFD registration/open helpers from `uffd-common`. Uses kselftest plan/result APIs directly.
- Risks/study notes: THP handling temporarily mutates system THP settings and restores them; swap-dependent cases can skip if `MADV_PAGEOUT` is ineffective; `mmap_aligned()` is essential because the test wants remap targets aligned to folio size.

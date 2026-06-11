# Research: sources/bpf-next/mm/mapping_dirty_helpers.c

Source group: `group-004004-6f1d19efd38f`
Grouped report: `Docs/researches/groups/group-004004-6f1d19efd38f_research.md`

## `sources/bpf-next/mm/mapping_dirty_helpers.c`

- Purpose: Supplies helpers for shared file mappings to either write-protect PTEs or clear-and-record dirty PTEs across an address-space page-index range.
- Core APIs: `wp_shared_mapping_range()` write-protects writable shared PTEs; `clean_record_shared_mapping_range()` clears dirty bits and records corresponding address-space offsets in a caller-provided bitmap.
- Main data structures: `struct wp_walk` tracks MMU notifier range, narrowed TLB-flush interval, and count of modified PTEs; `struct clean_walk` extends it with bitmap metadata and first/last dirty-offset tracking.
- Key callbacks: `wp_pte()` does per-PTE wrprotect; `clean_record_pte()` does per-PTE clean plus bitmap accounting; `wp_clean_pre_vma()`/`wp_clean_post_vma()` bracket cache flush, mmu notifier invalidation, pending-TLB accounting, and final range flush.
- Walk policy: `wp_clean_test_walk()` restricts operation to writable shared non-hugetlb VMAs. `wp_clean_pmd_entry()` and `wp_clean_pud_entry()` refuse to split THP/huge mappings and warn if dirty/write-enabled huge entries are encountered, preserving dirty-tracking correctness at PTE granularity.
- Dependencies: uses `walk_page_mapping()`, `i_mmap_lock_read()`, mmu notifiers, cache/TLB flush primitives, and PTE modification helpers. This is tightly coupled to filesystem/pagecache dirty tracking and page_mkwrite-style workflows.
- Integration role: intended for filesystems or writeback/dirty-tracking code that needs precise shared-mapping dirty state while coordinating with MMU notifiers and minimizing TLB flush scope.
- Risks: the guarantees are intentionally one-sided: new dirties can appear during/after the walk, so callers needing a closed dirty set must combine this with prior write-protection and external write blocking. Huge PMD/PUD mappings are skipped, so consumers must tolerate incomplete coverage on THP-backed shared mappings.
- Study notes: the most important contract is in the comment above `clean_record_shared_mapping_range()`: it explains what is and is not guaranteed about dirty-bit capture. The pre/post-VMA notifier and TLB logic is the synchronization backbone.

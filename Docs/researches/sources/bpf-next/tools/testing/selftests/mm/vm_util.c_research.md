# Research: sources/bpf-next/tools/testing/selftests/mm/vm_util.c

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/vm_util.c`
- Purpose: shared MM selftest utility library covering pagemap inspection, hugepage/smaps queries, sysfs/procfs helpers, UFFD register wrappers, KSM control, and misc VM convenience functions.
- Important symbols/config: pagemap readers (`pagemap_get_entry()`, `pagemap_is_*()`), `read_pmd_pagesize()`, `check_huge_*()`, `default_huge_page_size()`, `detect_hugetlb_page_sizes()`, `uffd_register_with_ioctls()`/`uffd_unregister()`, procmap query helpers, `sys_mremap()`, KSM helpers, and hwpoison `unpoison_memory()`.
- Dependencies/integration: central dependency for the MM selftests shown here; talks to `/proc/*`, `/sys/kernel/mm/*`, `PAGEMAP_SCAN`, `PROCMAP_QUERY`, `UFFDIO_REGISTER`, and several debug/sysfs interfaces.
- Risks/study notes: many helpers exit the test immediately on unexpected kernel/userspace mismatches; `page_entry_is()` cross-checks pagemap reads against `PAGEMAP_SCAN` categories when available, which makes this file both a helper layer and a consistency checker.

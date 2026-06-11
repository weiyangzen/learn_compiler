# Research: sources/bpf-next/arch/x86/mm/pat/cpa-test.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/pat/cpa-test.c`
- Purpose: self-test for change-page-attribute (CPA) code by toggling a software PTE bit on random direct-map pages and verifying large-page splitting/reversion behavior.
- Important symbols/config: `pageattr_test()`, `print_split()`, random test arrays, and three mutation paths: `change_page_attr_set()`, `change_page_attr_set(... array ...)`, and `cpa_set_pages_array()`. Started by `device_initcall(start_pageattr_test)`.
- Dependencies/integration/risks/study notes: depends on direct-map traversal via `lookup_address()`, `max_pfn_mapped`, and CPA APIs. Risk is test intrusiveness and assumptions about large-page layout; it is diagnostic code intended to catch regressions in split/merge accounting and executable-range preservation.

# Research: sources/bpf-next/include/trace/events/huge_memory.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/huge_memory.h`
- Purpose: traces khugepaged / THP collapse scanning outcomes, file-backed collapse attempts, swapin, and scan progress.
- Important symbols: `SCAN_STATUS` macro both exports enums and feeds `__print_symbolic`; events include `mm_khugepaged_scan_pmd`, `mm_collapse_huge_page[_isolate|_swapin]`, `mm_khugepaged_scan_file`, `mm_khugepaged_collapse_file`, and `mm_khugepaged_scan`.
- Dependencies/integration: uses `struct mm_struct`, `struct folio`, `struct file`, and `folio_pfn()` without including their full definitions here. Risk/study note: filenames come from `d_iname`, so traces only show the inline dentry name; consumers should treat status strings as the primary semantic interface.

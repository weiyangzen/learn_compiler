# Research: sources/bpf-next/mm/khugepaged.c

Source group: `group-004002-acc9844e4789`
Grouped report: `Docs/researches/groups/group-004002-acc9844e4789_research.md`

## `sources/bpf-next/mm/khugepaged.c`
- Purpose: khugepaged daemon and forced-collapse implementation for anonymous and file-backed THP collapse, plus sysfs tunables, MM registration, background scanning, and collapse result taxonomy.
- Important symbols/config: large `enum scan_result`; tunables `khugepaged_pages_to_scan`, `*_sleep_millisecs`, `khugepaged_max_ptes_none/swap/shared`; `struct collapse_control`; `struct khugepaged_scan`; sysfs attributes under `khugepaged`; thread lifecycle in `start_stop_khugepaged()`.
- Dependencies: deep MM stack: VMAs, PMDs/PTEs, anon/file/shmem collapse, MMU notifiers, swapin, rmap, LRU isolation, memcg charging, page-table allocation/free, userfaultfd, KSM/shmem/filemap helpers, tracepoints.
- Integration role: background daemon scans registered `mm`s and opportunistically collapses PMD-sized regions; same machinery also powers `madvise_collapse()` for explicit user-triggered collapse. Handles anon collapse, file/shmem collapse, and pte-mapped-THP promotion/retraction.
- Risks: highly concurrent and stateful. Many paths deliberately drop/reacquire `mmap_lock`, revalidate VMAs/PMDs, and manage notifier windows; errors are encoded in `scan_result` and often indicate transient races or policy constraints. File collapse has especially intricate rollback logic around XArray, holes, writeback, and page-table retraction.
- Study notes: useful reading order is: tunables/registration -> scan loop (`collapse_scan_mm_slot`) -> anon collapse (`collapse_scan_pmd`/`collapse_huge_page`) -> file collapse (`collapse_scan_file`/`collapse_file`) -> explicit API `madvise_collapse()`. The `scan_result` enum is the key to understanding control flow and user-visible errno mapping.

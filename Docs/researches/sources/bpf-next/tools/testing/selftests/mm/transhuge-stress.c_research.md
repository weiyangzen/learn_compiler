# Research: sources/bpf-next/tools/testing/selftests/mm/transhuge-stress.c

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/transhuge-stress.c`
Purpose: long-running stress benchmark for transparent huge pages, compaction, and migration behavior. Important flow: allocate a hugepage-aligned region, `MADV_HUGEPAGE` it, repeatedly call `allocate_transhuge()` for each HPAGE chunk, track PFN diversity via `/proc/self/pagemap`, and then partially `MADV_DONTNEED` each THP to force repeated reallocation. Dependencies are `vm_util.h`, `thp_settings.h`, `kselftest.h`, `/proc/self/pagemap`, optional file-backed mappings, and THP availability. Study notes: unlike the more deterministic harness tests, this is primarily a throughput/stability loop that reports succeed/failed counts and page diversity over time.

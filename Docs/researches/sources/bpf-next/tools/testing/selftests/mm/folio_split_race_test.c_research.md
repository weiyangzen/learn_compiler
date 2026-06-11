# Research: sources/bpf-next/tools/testing/selftests/mm/folio_split_race_test.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/folio_split_race_test.c`
Purpose: race test for shmem THP folio splitting during hole punching versus concurrent readers validating page contents.

Important symbols/configuration: `FILE_SIZE` spans `NR_PMD_PAGE` hugepages; pages are initialized with `FILL_BYTE` plus embedded index; `NUM_READER_THREADS=16`; `run_iteration()` creates shared anonymous mapping with `MADV_HUGEPAGE`, checks for huge shmem, spawns readers, punches holes via `MADV_REMOVE`, then reports any corruption.

Dependencies: THP/shmem support, `vm_util.h` helper `check_huge_shmem()`, `thp_settings.h`, pthreads, root for THP settings manipulation.

Integration role: targeted regression for a specific MM race between `folio_split()` and `filemap_get_entry()`.

Risks: race tests are inherently probabilistic; `MADV_REMOVE` over anonymous `MAP_SHARED|MAP_ANONYMOUS` shmem-backed mapping depends on kernel support; any detected mismatch is treated as corruption, but test intentionally skips punched ranges.

Study notes: cleanup is careful: THP settings are restored via `atexit` and signal handlers, which matters for system-wide shmem THP state.

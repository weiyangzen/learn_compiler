# Research: sources/bpf-next/tools/testing/selftests/mm/guard-regions.c

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/guard-regions.c`
- Purpose: exhaustive kselftest coverage for `MADV_GUARD_INSTALL` / `MADV_GUARD_REMOVE` across anonymous, shmem, and local file-backed VMAs.
- Important symbols/config: `enum backing_type`; fixture variants `anon`/`shmem`/`file`; `mmap_()` centralizes backing-specific `mmap()` flags; signal-based probes `try_read_buf()` / `try_write_buf()` / `try_read_write_buf()` detect SIGSEGV without crashing; helpers for pagemap/procmap/pattern setup validate data preservation and VMA metadata.
- Dependencies: `kselftest_harness.h`, `vm_util.h`, `thp_settings.h`, `../pidfd/pidfd.h`, Linux UAPI for `userfaultfd`, `process_madvise`, pagemap scan, THP, memfd, seals.
- Integration role: validates MM guard-region semantics against `madvise`, `munmap`, `mprotect`, `mremap`, `fork`, `MADV_*` reclaim/populate hints, `userfaultfd`, pagemap flags, THP collapse rejection, and file-backed corner cases.
- Risks: heavy dependence on kernel config, privileges, filesystem behavior, THP availability, `userfaultfd`/`process_madvise` permissions; signal-jump probing is intentionally nontrivial and can hide subtle control-flow issues; some tests are explicitly skipped when local filesystem VMA merging is not “sane”.
- Study notes: key behavioral expectations are “guards survive non-destructive operations”, “unmap/remap clears guards”, “guards are per-mapping even for `MAP_PRIVATE`”, and “observable through `/proc/self/pagemap` and `PAGEMAP_SCAN`”.

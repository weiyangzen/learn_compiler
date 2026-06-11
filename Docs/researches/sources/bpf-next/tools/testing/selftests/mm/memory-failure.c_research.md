# Research: sources/bpf-next/tools/testing/selftests/mm/memory-failure.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/memory-failure.c`
- Purpose/integration: functional selftest for memory failure injection with `MADV_HWPOISON` and `MADV_SOFT_OFFLINE` on anonymous pages and shared file-backed page cache.
- Key points: fixture variants select hard vs soft injection, `prepare()` snapshots PFN and `HardwareCorrupted`, `check()` distinguishes SIGBUS cases from migration/replacement cases, and `cleanup()` calls `unpoison_memory()` then rechecks flags/accounting; dependencies are `vm_util.h` pagemap/kpageflags helpers, `kselftest_harness.h`, privileged poison support, and a non-tmpfs filesystem for page-cache cases; risks/study notes: this code assumes precise kernel-visible PFN flag transitions and SIGBUS metadata, so it is tightly coupled to low-level MM behavior.

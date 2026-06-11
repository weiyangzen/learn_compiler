# Research: sources/bpf-next/tools/testing/selftests/mm/uffd-stress.c

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/uffd-stress.c`
- Purpose: long-running stress test that repeatedly “bounces” page ownership from `area_src` to `area_dst` under concurrent userfaultfd servicing, background copying, and lock/counter verification.
- Important symbols/config: bounce mode bits (`BOUNCE_RANDOM`, `BOUNCE_RACINGFAULTS`, `BOUNCE_VERIFY`, `BOUNCE_POLL`); thread roles `locking_thread()`, `uffd_read_thread()`/`uffd_poll_thread()`, `background_thread()`; `userfaultfd_stress()` owns registration, per-bounce setup, verification, and source/destination swapping.
- Dependencies/integration: relies heavily on `uffd-common.*` for memory setup and fault servicing, `vm_util` helpers for page-size/hugetlb queries, `ksft_*` for skips/messages, and `getrandom()` for randomized page selection.
- Risks/study notes: correctness depends on the exact ordering of `release_pages()`, registration, and swapping to avoid stale zeropages or THP/VMA merge artifacts; `parse_test_type_arg()` also probes kernel feature availability and downgrades write-protect testing when unsupported.

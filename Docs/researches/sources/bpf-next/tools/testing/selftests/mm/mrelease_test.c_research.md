# Research: sources/bpf-next/tools/testing/selftests/mm/mrelease_test.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/mrelease_test.c`
- Purpose/integration: exercises `process_mrelease()` by creating a child that allocates and faults anonymous memory, then killing it and trying to reap its memory through a pidfd.
- Key points: `run_negative_tests()` checks invalid flags and the “live-but-not-dying” case, `alloc_noexit()` keeps the child alive until reparenting/kill, and the parent retries with doubling sizes on `ESRCH` to widen the reaping window; dependencies are `pidfd_open`, `process_mrelease`, `vm_util.h` page-size helper, and kill/wait synchronization; risks/study notes: this is intentionally race-sensitive and may grow the child allocation up to 1 GiB.

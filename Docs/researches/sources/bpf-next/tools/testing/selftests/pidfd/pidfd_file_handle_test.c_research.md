# Research: sources/bpf-next/tools/testing/selftests/pidfd/pidfd_file_handle_test.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_file_handle_test.c`
Purpose: tests pidfs export operations using `name_to_handle_at()` and `open_by_handle_at()` across same/child/foreign PID namespaces and process lifetime states. Important symbols: `FIXTURE(file_handle)` creating parent and three children with pidfds, tests for same-pidns decode, child-pidns decode, foreign-pidns failure, exited/reaped behavior, valid/invalid open flags, handle flags, lookup rejection, and `FD_PIDFS_ROOT` decoding. Dependencies/integration: depends on pidfs support, `MAX_HANDLE_SZ`, `open_by_handle_at`, `name_to_handle_at(AT_EMPTY_PATH)`, and pidfd lifetime semantics. Risks/study notes: this file is probing very new pidfs ABI behavior; success is established via `fstat` dev/inode equality, and several tests hinge on precise reaped-vs-unreaped distinctions.

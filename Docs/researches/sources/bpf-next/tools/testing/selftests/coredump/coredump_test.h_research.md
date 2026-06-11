# Research: sources/bpf-next/tools/testing/selftests/coredump/coredump_test.h

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/coredump/coredump_test.h`
Purpose: shared fixture and helper declarations for all coredump tests. Important symbols: `FIXTURE(coredump)` with saved `core_pattern`, server PID, and detached tmpfs fd; helper declarations for socket setup, pidfd inspection, protocol parsing, tmpfile creation, and worker processing; inline `wait_and_check_coredump_server()`. Dependencies: `linux/coredump.h`, `kselftest_harness`, and `../pidfd/pidfd.h`. Integration role: centralizes the test contract between C test files and `coredump_test_helpers.c`. Risks: fixture teardown expectations are implicit; protocol helpers assume kernel UAPI structs from current headers. Study notes: this header only declares helpers, so behavioral detail lives primarily in the helper C implementation.

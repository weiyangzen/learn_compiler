# Research: sources/bpf-next/tools/testing/selftests/bpf/test_progs.h

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_progs.h`
- Purpose: shared test harness API/macros for `test_progs`-style selftests.
- Important symbols/config:
  - Declares `enum verbosity`, filter structs, per-subtest/test state structs, IPC `struct msg`, and global `env`.
  - Assertion/reporting macros (`ASSERT_*`, `CHECK`, `PRINT_FAIL`) all route failures through `test__fail()` and stdout logging.
  - Helper inline utilities: `ptr_to_u64`, `u64_to_ptr`, `id_from_prog_fd`, `id_from_link_fd`.
  - Defines loader helpers like `RUN_TESTS(skel)` and `struct test_loader`.
- Dependencies:
  - Pulls in a large base of libc, kernel UAPI, libbpf, and local headers (`bpf_util.h`, `trace_helpers.h`, `testing_helpers.h`, etc.).
  - Includes generated/curated test lists from `<prog_tests/tests.h>`.
- Integration role: canonical interface between individual test files and the generic harness in `test_progs.c`.
- Risks:
  - Macros depend on local identifiers like `duration`/`tattr.duration`; misuse outside intended patterns can miscompile.
  - Some helpers assume libbpf-style error pointers or valid fd semantics.
- Study notes:
  - The distinction between `ASSERT_*` and `CHECK*` matters: both report, but assertions are designed for common test expectations with consistent wording.
  - `struct test_env` fields explain nearly all global runtime behavior seen in `test_progs.c`.

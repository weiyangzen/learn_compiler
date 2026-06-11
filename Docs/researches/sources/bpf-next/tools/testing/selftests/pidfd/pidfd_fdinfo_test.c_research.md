# Research: sources/bpf-next/tools/testing/selftests/pidfd/pidfd_fdinfo_test.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_fdinfo_test.c`
Purpose: validates `/proc/self/fdinfo/<pidfd>` contents, especially `Pid:` and `NSpid:` for live, dead, and sibling-namespace cases. Important symbols: local `struct error` reporting layer, `clone_newns()`, `verify_fdinfo()`, `child_fdinfo_nspid_test()`, and top-level checks `test_pidfd_fdinfo_nspid()` / `test_pidfd_dead_fdinfo()`. Dependencies/integration: combines `clone()` with `CLONE_PIDFD|CLONE_NEWPID|CLONE_NEWNS`, remounts `/proc` inside children, and uses `pidfd.h` wait helpers. Risks/study notes: error handling distinguishes fatal vs skip vs xfail through custom codes, and the sibling-namespace case specifically expects `NSpid:\t0`.

# Research: sources/bpf-next/tools/testing/selftests/openat2/resolve_test.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/openat2/resolve_test.c`
Purpose: exhaustive path-resolution matrix for `RESOLVE_BENEATH`, `RESOLVE_IN_ROOT`, `RESOLVE_NO_XDEV`, `RESOLVE_NO_MAGICLINKS`, and `RESOLVE_NO_SYMLINKS`. Important symbols: `setup_testdir()` constructs a deliberately tricky symlink/mount topology, `struct basic_test`, and `test_openat2_opath_tests()` with 88 declarative cases. Dependencies/integration: requires root, mount namespace isolation (`unshare(CLONE_NEWNS)` and tmpfs mount), helpers’ `sys_openat2()`/`fdequal()`, and `/proc/self` magic-link behavior. Risks/study notes: the test semantics encode subtle kernel guarantees around mount crossings and magic-links; because many expected outputs are path-equality checks through `/proc/self/fd`, understanding `fdequal()` is key.

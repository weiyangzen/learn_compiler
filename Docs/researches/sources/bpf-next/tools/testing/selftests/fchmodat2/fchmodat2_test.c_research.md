# Research: sources/bpf-next/tools/testing/selftests/fchmodat2/fchmodat2_test.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/fchmodat2/fchmodat2_test.c`
Purpose: exercises raw `fchmodat2` semantics on regular files and symlinks, especially `AT_SYMLINK_NOFOLLOW`.

Important symbols/configuration: syscall wrapper `sys_fchmodat2()`, temp fixture-like helpers `setup_testdir()`/`cleanup_testdir()`, `expect_mode()`, and test bodies `test_regfile()` and `test_symlink()`. Symlink mode expectations use full `st_mode` constants like `0120777` and `0120600`.

Dependencies/integration: direct syscall via `__NR_fchmodat2`, `fstatat(AT_SYMLINK_NOFOLLOW)`, `symlinkat`, `openat`, and `kselftest.h`. It validates both target-following and nofollow behavior.

Risks/study notes: cleanup has a likely bug path: `err_symlink`/`err_regfile` call `unlinkat(testdir->dfd, ...)` before `testdir->dfd` is assigned from local `dfd`. The symlink nofollow case is filesystem-dependent and converts unsupported behavior into `SKIP`, which is explicitly documented in comments.

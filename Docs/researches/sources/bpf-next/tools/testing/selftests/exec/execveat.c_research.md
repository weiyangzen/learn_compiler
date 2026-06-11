# Research: sources/bpf-next/tools/testing/selftests/exec/execveat.c

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/exec/execveat.c`
Purpose: comprehensive selftest for `execveat(2)` covering relative/absolute execution, `AT_EMPTY_PATH`, `O_PATH`, symlinks, scripts, deleted/renamed files, path length near `PATH_MAX`, and `/proc/self/comm` naming. Important symbols: `execveat_()` raw syscall wrapper; `_check_execveat_fail()` and `check_execveat_invoked_rc()` drive TAP-style pass/fail reporting; `check_execveat_pathmax()` synthesizes very long paths; `prerequisites()` creates ephemeral copies, a script, fifo, and subdirs used by the suite. Dependencies: `kselftest.h`, built helper artifacts from the Makefile, kernel `execveat` support. Integration role: primary syscall contract test for `execveat`, including subtle interpreter and deleted-file cases. Risks/study notes: expected script exit codes allow both `126` and `127` in some long-path cases; many scenarios depend on Linux `/proc/self/fd` and shell interpreter behavior.

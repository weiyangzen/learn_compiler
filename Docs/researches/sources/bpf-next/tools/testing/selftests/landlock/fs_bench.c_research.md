# Research: sources/bpf-next/tools/testing/selftests/landlock/fs_bench.c

Source group: `group-004630-6552db5f0b15`
Grouped report: `Docs/researches/groups/group-004630-6552db5f0b15_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/fs_bench.c`
- Purpose: standalone benchmark for costly Landlock filesystem access checks on very deep directory hierarchies.
- Important symbols/config: CLI flags `-L`, `-d`, `-n`; defaults `num_subdirs=10000`, `num_iterations=100000`; benchmarked access is repeated `openat(curr, "file.txt", O_CREAT|O_TRUNC|O_WRONLY)` from the deepest directory.
- Core flow: `build_directory()` optionally creates a ruleset allowing only `LANDLOCK_ACCESS_FS_IOCTL_DEV`, adds one path-beneath rule per nested directory while creating the directory chain, then enforces the ruleset. The main loop performs repeated denied writes; `remove_recursively()` tears the tree down afterward.
- Dependencies/integration: uses Landlock syscalls via `wrappers.h`, `prctl(PR_SET_NO_NEW_PRIVS)`, and standard timing via `times()`/`struct tms`. It is built by the Landlock Makefile but is not a kselftest harness test case.
- ABI/binary-relevant details: requires Landlock ABI `>= 7`; uses `LANDLOCK_ACCESS_FS_IOCTL_DEV`, `WRITE_FILE`, and `MAKE_REG` in the ruleset, but only grants `IOCTL_DEV` on ancestors so the file creation/write attempt should fail with `EACCES`.
- Risks: benchmark correctness depends on running in a writable working directory and on cleanup succeeding after large directory creation; loop counter uses `int i` against `size_t num_iterations`, which is fine for defaults but is a narrowing detail to notice.
- Study notes: the benchmark is specifically shaped to amplify path-walk cost under stacked Landlock checks, not to measure ruleset construction overhead.

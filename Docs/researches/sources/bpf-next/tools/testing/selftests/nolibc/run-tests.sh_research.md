# Research: sources/bpf-next/tools/testing/selftests/nolibc/run-tests.sh

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/nolibc/run-tests.sh`
Purpose: cross-architecture runner for the nolibc test suite, optionally downloading prebuilt crosstool toolchains and invoking `Makefile.nolibc` in `run` or `run-user` mode. Important configuration: `all_archs`, `crosstool_version`, `download_location`, `build_location`, `test_mode`, `werror`, `llvm`, and arch normalization helpers `crosstool_arch()` / `crosstool_abi()`. Dependencies/integration: expects kernel-hosted crosstool tarballs, `curl`, `tar`, `realpath`, and the nolibc makefile targets `defconfig`, `run`, `run-user`, `report`; it copies `run.out` per-arch after execution. Risks/study notes: global `CFLAGS_EXTRA` is mutated in `test_arch()`, unsupported combinations are hardcoded (`m68k`/`sh4` with LLVM, `x32` in user mode), and failures are surfaced through `swallow_output()` which hides successful logs but prints full failing command output.

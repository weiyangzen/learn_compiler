# Research: sources/bpf-next/tools/testing/selftests/powerpc/benchmarks/fork.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/benchmarks/fork.c`
Purpose: benchmark thread creation, `fork()`, `vfork()`, and optional `execve("./exec_target")` loops. Important configuration is the CLI flags `--fork`, `--vfork`, `--exec`, `--timeout`, plus CPU affinity control and per-second signal-based reporting. Integration uses the local `exec_target` helper when requested; study notes are that `vfork()` plus optional exec is intentionally delicate, and the code changes CWD to the binary directory so `./exec_target` resolves predictably.

# Research: sources/bpf-next/tools/perf/bench/syscall.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/bench/syscall.c`
- Purpose: simple syscall microbenchmarks for `getppid`, `getpgid`, `fork`, and `execve`.
- Important symbols: `loops`; `test_fork()` and `test_execve()` wrap child lifecycle; `bench_syscall_common()` selects default loop counts, dispatches the target syscall, times the run, and formats output; thin entrypoints map subcommands to syscall IDs.
- Dependencies: standard libc/syscall interfaces, perf bench formatting globals, parse-options.
- Integration role: registered in `builtin-bench.c` as the `syscall` collection.
- Risks: `case __NR_execve:` falls through to `default`, harmless here but easy to misread; uses `/bin/true` unconditionally for exec benchmark; no warmup or affinity control; `loops` is global and reused across invocations.
- Study notes: default loop count is drastically reduced for fork/exec benchmarks (`10000`) vs lightweight syscalls (`10000000`), so output comparability across subcommands is intentionally limited.

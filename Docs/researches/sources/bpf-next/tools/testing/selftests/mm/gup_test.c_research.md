# Research: sources/bpf-next/tools/testing/selftests/mm/gup_test.c

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/gup_test.c`
- Purpose: user-space driver for the kernel `gup_test` debugfs interface, covering benchmarks and basic tests for GUP, FOLL_PIN, long-term pinning, and page dumping.
- Important symbols/config: global `cmd`, `size`, `repeats`, thread count, and `FOLL_WRITE`; `gup_thread()` performs ioctl loops and prints timing or completion; getopt flags choose command (`-u`, `-a`, `-L`, `-U`, `-b`, `-c`), mapping mode, THP hinting, file source, and per-call page count.
- Dependencies: `mm/gup_test.h`, `kselftest.h`, `vm_util.h`, pthreads, debugfs file `/sys/kernel/debug/gup_test`.
- Integration role: a standalone exerciser/benchmark for kernel GUP test hooks, including multi-threaded invocation against one mapped region.
- Risks: assumes root/debugfs availability; shared `struct gup_test gup` is copied per thread so command arguments are stable, but global `cmd/size/repeats` mean one-process/one-mode execution only; opens target file with `O_RDWR|O_CREAT`, so test side effects depend on `-f`.
- Study notes: useful for understanding userspace contract of `struct gup_test`, especially `nr_pages_per_call`, `gup_flags`, `which_pages[]`, and the benchmark/basic ioctl split.

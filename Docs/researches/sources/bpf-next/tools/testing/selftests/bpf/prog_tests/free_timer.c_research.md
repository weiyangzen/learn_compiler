# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/free_timer.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/free_timer.c`
Purpose: concurrency test for starting and overwriting BPF timers from two host threads pinned to different CPUs. Key pieces are `struct run_ctx`, `start_timer_fn()`, `overwrite_timer_fn()`, the `pthread_barrier_t notify`, and `wait_for_start()` using acquire/release atomics. Dependencies: `free_timer.skel.h`, pthreads, CPU affinity, and `bpf_prog_test_run_opts()` on two BPF programs. Risks/study notes: highly timing-sensitive, assumes CPUs 0 and 1 exist, and encodes per-thread failures as bit flags in the returned pointer value.

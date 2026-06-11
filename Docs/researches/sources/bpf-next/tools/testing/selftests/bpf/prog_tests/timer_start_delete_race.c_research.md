# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_start_delete_race.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_start_delete_race.c`
- Purpose: stresses a race between `bpf_timer_start()` and map element deletion that could lead to use-after-free.
- Important symbols: `ITERATIONS`, `struct ctx`, `start_timer_thread()`, `delete_elem_thread()`, `test_timer_start_delete_race()`. Coordination is via volatile `start`/`stop` flags and a shared `errors` counter.
- Dependencies: `timer_start_delete_race.skel.h`, pthreads, CPU affinity.
- Integration role: user-space stress harness intended to trigger kernel-side KASAN/UAF detection or a crash if the race still exists.
- Risks: race reproduction is timing-sensitive; the test only directly asserts no immediate thread-side errors. The main bug signal is external kernel detection.
- Study notes: thread pinning to CPU 0 and 1 is deliberate to maximize interleaving of the two competing operations.

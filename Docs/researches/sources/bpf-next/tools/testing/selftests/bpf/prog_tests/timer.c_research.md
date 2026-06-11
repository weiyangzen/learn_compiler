# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer.c`
- Purpose: comprehensive BPF timer selftest covering normal execution, async cancel, stress/race conditions, NMI-context interactions, and interrupt-context behavior.
- Important symbols: `timer_stress_runner()`, `run_nmi_test()`, `timer()`, `timer_cancel_async()`, `test_timer()`, and exported entry points like `serial_test_timer_stress_nmi_update()`. Shared state is read from skeleton `.bss`/`.data` fields such as `callback_check`, `err`, `ok`, `test_hits`, `update_hits`, and `cancel_hits`.
- Dependencies: `timer.skel.h`, `timer_failure.skel.h`, `timer_interrupt.skel.h`, pthreads, `perf_event_open`, fork/pipe/waitpid, and `bpf_program__attach_perf_event`.
- Integration role: exercises both syscall-triggered and perf/NMI-triggered timer code paths, plus verifier/attach failure coverage through `RUN_TESTS(timer_failure)`.
- Risks: concurrency-heavy stress loops can expose flakes; the NMI tests depend on perf support and host behavior and intentionally skip on unsupported platforms.
- Study notes: split it mentally into four groups: normal timer semantics, async-cancel semantics, threaded race stress, and perf/NMI/interrupt attach paths.

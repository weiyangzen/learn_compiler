# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_lockup.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_lockup.c`
- Purpose: reproduces or rules out a timer deadlock/lockup race by running two timer-triggering BPF programs from separate CPU-affined threads.
- Important symbols: `timer_lockup_thread()`, global `cpu`, `timer1_err`, `timer2_err`, `skip`, and `test_timer_lockup()`. The loop exits either on observed errors or after a bounded retry count that marks the test skipped.
- Dependencies: `timer_lockup.skel.h`, `pkt_v4`, pthread affinity APIs, `get_nprocs()`.
- Integration role: stress regression test for concurrent timer behavior on multi-CPU systems.
- Risks: explicitly probabilistic; it may skip if the race cannot be reproduced quickly. Thread creation failure handling is a bit rough (`pthread_exit(&thrds[0])` path is notable).
- Study notes: the key result check is permissive: only `0` or `-EDEADLK` are accepted for each timer error slot.

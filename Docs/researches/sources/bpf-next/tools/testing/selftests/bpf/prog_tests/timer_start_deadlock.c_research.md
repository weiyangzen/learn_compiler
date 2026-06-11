# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_start_deadlock.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_start_deadlock.c`
- Purpose: regression test ensuring a timer-start path no longer deadlocks the kernel.
- Important symbols: `test_timer_start_deadlock()`, `skel->progs.start_timer`, `skel->bss->tp_called`.
- Dependencies: `timer_start_deadlock.skel.h`, `bpf_prog_test_run_opts`.
- Integration role: very direct “run the program; if kernel deadlocks this never returns” guardrail.
- Risks: mostly liveness-based; absence of a hang is the main signal.
- Study notes: this is intentionally minimal. The assertion on `tp_called` gives one positive proof that the traced path executed.

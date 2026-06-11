# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/timer_start_deadlock.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_start_deadlock.c`
Purpose: regression test that calling `bpf_timer_start()` from an `hrtimer_start` tracepoint on the same BPF timer does not deadlock. Important symbols: `timer_map`, globals `in_timer_start` and `tp_called`, tracepoint program `tp_hrtimer_start`, syscall program `start_timer`. Dependencies/integration: `start_timer` arms the timer twice so the second kernel `hrtimer_start()` emits `was_armed=1`; tracepoint handler re-enters `bpf_timer_start()`. Risks/study: NULL check is intentionally omitted per comment; test is about lock ordering rather than timer payload behavior.

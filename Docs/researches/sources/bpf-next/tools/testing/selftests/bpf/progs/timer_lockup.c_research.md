# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/timer_lockup.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_lockup.c`
Purpose: deadlock regression test for two CPU-pinned timers cancelling each other from callbacks. Important symbols: `timer1_map`, `timer2_map`, `timer_cb1`, `timer_cb2`, and error globals `timer1_err`, `timer2_err`. Dependencies/integration: TC programs arm each timer with `BPF_F_TIMER_CPU_PIN`, then callbacks look up and cancel the opposite timer. Risks/study: important edge case is nested timer-cancel interaction under pinned execution; errors are surfaced by return codes.

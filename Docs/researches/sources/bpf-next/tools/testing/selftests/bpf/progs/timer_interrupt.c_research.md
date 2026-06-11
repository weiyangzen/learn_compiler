# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/timer_interrupt.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_interrupt.c`
Purpose: checks interrupt-context properties of timer callbacks. Important symbols: globals `preempt_count`, `in_interrupt`, `in_interrupt_cb`; array map `array`; callback `timer_in_interrupt()` calling `get_preempt_count()` and `bpf_in_interrupt()`. Dependencies/integration: attaches on `fentry/bpf_fentry_test1` to initialize and start a timer. Risks/study: behavior is context-sensitive; the file is mainly an observability probe for interrupt-state propagation into callbacks.

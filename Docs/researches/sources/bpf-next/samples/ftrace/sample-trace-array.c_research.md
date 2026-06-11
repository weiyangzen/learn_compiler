# Research: sources/bpf-next/samples/ftrace/sample-trace-array.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/ftrace/sample-trace-array.c`
- Purpose: sample module showing kernel-side creation and use of a named ftrace instance (`trace_array`).
- Key symbols: `trace_array_get_by_name("sample-instance", "sched,timer,kprobes")` creates/gets an instance; `trace_array_printk()` and `trace_sample_event()` write into that instance; a timer/work item later disables the custom event.
- Dependencies/integration: depends on the generated tracepoint from `sample-trace-array.h`, workqueues, timers, and trace-array APIs.
- Risks/study notes: reference management is split between `trace_array_put()` in the worker thread and `trace_array_destroy()` on module exit; sample assumes thread start succeeds quickly enough that timer/work ordering is sane.

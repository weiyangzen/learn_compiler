# Research: sources/bpf-next/samples/ftrace/ftrace-direct.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/ftrace/ftrace-direct.c`
- Purpose: simplest direct ftrace example, logging `wake_up_process()` invocations.
- Key symbols: `my_direct_func(struct task_struct *p)` prints task name/PID; init filters on `wake_up_process` and registers a single direct trampoline.
- Dependencies/integration: showcases the minimum direct-ftrace plumbing plus arch assembly wrapper.
- Risks/study notes: handler uses `trace_printk()`, so it is sample/debug oriented; arch trampolines are still the critical implementation detail.

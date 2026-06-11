# Research: sources/bcc/tools/oomkill.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/oomkill.py`
Purpose: modern OOM killer tracer that also captures a user stack trace for the killed task context. Important symbols: `data_t` adds `stack_id`, `BPF_STACK_TRACE(stack_traces, 1024)`, `kprobe__oom_kill_process(struct oom_control *oc, const char *message)`, and Python `print_event()` walking `stack_traces`. Dependencies/integration: relies on newer `oom_kill_process` signature and `oc->chosen`/`oc->totalpages`; symbolization uses `b.sym(addr, event.tpid)`. Risks/study notes: comment says “user stack trace,” but because capture occurs in a kernel kprobe context on the triggering task, stack availability and interpretation can be limited; still integrates cleanly with the older loadavg context line.

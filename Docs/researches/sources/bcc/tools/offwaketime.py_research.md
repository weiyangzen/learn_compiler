# Research: sources/bcc/tools/offwaketime.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/offwaketime.py`
Purpose: blocked-time profiler that correlates target off-CPU stacks with waker stacks, now preferring raw tracepoints and falling back to kprobes. Important symbols: PID list parsing via `positive_int()`, `build_filter()`, maps `start`, `wokeby`, `counts`, `stack_traces`, shared helpers `waker()` and `oncpu()`, plus raw tracepoint variants for `sched_switch`/`sched_wakeup`. Dependencies/integration: relies on `BPF.support_raw_tracepoint()`, `kernel_struct_has_field()` for `state/__state`, and symbolization through `b.sym`/`b.ksym`; probe strategy is selected at runtime. Risks/study notes: stores at most five PIDs/TIDs from CLI, so filtering is intentionally bounded; wake attribution is best-effort because `wokeby` entries can be overwritten or absent; stack-walk slicing (`[1:]`) intentionally hides top helper frames but can complicate exact frame accounting.

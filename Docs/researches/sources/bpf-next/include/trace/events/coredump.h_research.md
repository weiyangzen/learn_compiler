# Research: sources/bpf-next/include/trace/events/coredump.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/coredump.h`
- Purpose: single `coredump` tracepoint emitted when a coredump attempt starts.
- Important symbols/configuration: captures triggering signal and `current->comm` into a fixed `TASK_COMM_LEN` array.
- Dependencies: `linux/sched.h`, `linux/tracepoint.h`.
- Integration role: provides a stable observation point at coredump start for monitoring/forensics tools.
- Risks: only signal and task name are logged; no PID, executable path, or outcome is included here. The comment describes interface stability, so field changes would be ABI-sensitive.
- Study notes: the header is intentionally narrow and documentation-heavy, signaling that the tracepoint is meant as a public monitoring hook.

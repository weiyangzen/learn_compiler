# Research: sources/bcc/tools/exitsnoop.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/exitsnoop.py`
Purpose: trace process or thread exits from `sched:sched_process_exit`, with optional fail-only filtering, timestamps, labels, and importable module API.
Important symbols/config: `_embedded_c()` synthesizes the BPF program with `FILTER_PID`, `FILTER_EXIT_CODE`, and `PROCESS_START_TIME_NS`; `initialize()` retries with `--timespec` for older kernels exposing `task->start_time` differently.
Dependencies/integration: tracepoint-only design, no manual attach logic beyond BPF loading; module-style `initialize()` and `snoop()` make this reusable outside script mode.
Risks/study notes: default mode suppresses thread exits by requiring `pid==tgid`; start-time compatibility detection is heuristic and error-string-based; event output infers signal/core-dump status from `exit_code` bit packing.

# Research: sources/bcc/tools/lib/uflow.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/lib/uflow.py`
- Purpose: live execution-flow tracer for high-level language methods, printing nested entry/return events with indentation.
- Important symbols/config: `call_t.depth` packs both nesting depth and direction bit; `entry` map tracks current depth per `pid_tgid`; optional prefix filters are compiled into small `prefix_*` helpers for class/method matching.
- Dependencies/integration: language-specific USDT probe sets are enabled through `enable_probe`; perf output is decoded into a stream of formatted call lines.
- Risks/study notes: depth tracking is per thread, not per distinct call stack frame; return probes decrement depth even if entry was missed, but guard against underflow; Tcl has no class/file info.

# Research: sources/bcc/tools/deadlock.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/deadlock.py`
Purpose: user-space controller and graph analysis for `deadlock.c`, attaching probes, reconstructing the mutex graph, detecting cycles, and printing evidence.
Important symbols/config: custom `DiGraph`, SCC/cycle detection adapted from networkx, `print_cycle()` for reporting, and `symbolize_with_objdump()` fallback for user symbols; CLI allows custom lock/unlock symbols and graph dump sizing knobs.
Dependencies/integration: loads `deadlock.c`, substitutes map sizes, attaches clone kretprobe and per-symbol uprobes on the target binary or pthread library, then reads `edges`, `thread_to_parent`, and `stack_traces`.
Risks/study notes: scans the full `edges` map every second, so large graphs can be expensive; correctness depends on symbolized lock/unlock functions not being inlined and on complete attach order; only cycles observed during tracing are detectable.

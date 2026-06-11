# Research: sources/bpftrace/src/ast/passes/pid_filter_pass.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/pid_filter_pass.cpp`
- Purpose: injects an AST-level `pid` guard into probes when attach-time pid filtering is unavailable for the probe type.
- Important symbols: `probe_needs_pid_filter()`, `create_pid_filter()`, `PidFilterPass`.
- Dependencies/integration: depends on `BPFtrace::pid()`, probe provider classification via `probetype()`, and AST synthesis of `if (pid != X) return`.
- Risks/study notes: comment notes AOT incompatibility because code may already be generated; the first attach point needing filtering wraps the whole probe block and short-circuits further checks.

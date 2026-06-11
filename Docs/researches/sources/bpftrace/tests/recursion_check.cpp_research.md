# Research: sources/bpftrace/tests/recursion_check.cpp

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/recursion_check.cpp`
Purpose: tests `CreateRecursionCheckPass()` side effects on `BPFtrace::need_recursion_check_`. Important symbols: `test()` parses attachpoints then runs only recursion-check; `has_check` cases show the specific `fentry:vmlinux:queued_spin_lock_slowpath` probe triggers the flag. Dependencies/integration: lightweight pass pipeline with mock function info. Risks/study notes: this is policy-driven; any rename or widened/narrowed recursion criteria must update these expectations.

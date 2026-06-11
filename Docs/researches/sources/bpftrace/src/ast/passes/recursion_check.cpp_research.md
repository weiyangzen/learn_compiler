# Research: sources/bpftrace/src/ast/passes/recursion_check.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/recursion_check.cpp`
- Purpose: detects dangerous `fentry`/`fexit` attachments to known recursive kernel locking functions and enables runtime mitigation.
- Important symbols: `RECURSIVE_KERNEL_FUNCS`, `is_recursive_func()`, `RecursionCheck`, `CreateRecursionCheckPass()`.
- Dependencies/integration: uses `ProbeMatcher`, `FunctionInfo`, and mutates `bpftrace_.need_recursion_check_`; logs a warning instead of rejecting the script.
- Risks/study notes: scope is deliberately narrow and string-based; only matched function names in this hard-coded set trigger mitigation, so safety coverage is conservative rather than comprehensive.

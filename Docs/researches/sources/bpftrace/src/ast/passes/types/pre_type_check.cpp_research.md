# Research: sources/bpftrace/src/ast/passes/types/pre_type_check.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/types/pre_type_check.cpp`
- Purpose: runs early semantic validation that does not require full type inference: variable lifecycle checks, map-disallowed contexts, builtin arity/range checks, safe-mode restrictions, probe availability checks, and some literal-specific builtin validation.
- Important symbols: `VariablePreCheck`, `MapCheck`, `CallPreCheck`, `CALL_NARGS`, `CreatePreTypeCheckPass()`.
- Dependencies/integration: uses `BPFtrace` config/features, architecture register metadata, format-string-independent literal checks, and map-sugar helper sets; runs before full type checking.
- Risks/study notes: variable shadowing is disallowed, variables used before assignment only warn, and meta contexts (`sizeof`/`typeof`/`typeinfo`) suppress some assignment warnings; builtin-specific validation is extensive and centralized here, so later passes assume normalized nargs and literal invariants.

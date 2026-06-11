# Research: sources/bpftrace/src/ast/passes/types/type_checker.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/types/type_checker.cpp`
- Purpose: final AST type validation after type inference/cast insertion, including builtin arg types, map compatibility, control-flow constraints, cast legality, printable types, and unused map warnings.
- Important symbols: `TypeChecker`, `CALL_ARG_TYPE_SPEC`, `IsValidVarDeclType()`, `RunTypeChecker()`.
- Dependencies/integration: consumes `TypeMap`, `TypeMetadata`, `CDefinitions`, `BPFtrace` features/config, format-string parser, and BTF compatibility helpers; this is the main enforcement layer before codegen/resource use.
- Risks/study notes: builtin validation mixes generic arg-spec checks with deep per-function logic; loop context affects warnings (`print()` in loop) and legality (`ctx`-access builtins in `for`); map declaration compatibility is checked against inferred key/value types; non-void expression statements warn on discarded return values.

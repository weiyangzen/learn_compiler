# Research: sources/bpftrace/src/ast/passes/types/cast_creator.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/types/cast_creator.cpp`
- Purpose: inserts implicit casts required by resolved types for assignments, comparisons, calls, map keys/values, returns, ranges, tuples, and records.
- Important symbols: `try_tuple_cast()`, `try_record_cast()`, `try_expression_cast()`, `try_int_cast()`, `try_string_cast()`, `CastCreator`, `RunCastCreator()`.
- Dependencies/integration: uses `TypeMap`, `TypeMetadata`, parsed-type bridge, map-sugar helpers, BTF function prototypes, and `BPFtrace`; this is the main AST cast-injection stage before final type checking/codegen.
- Risks/study notes: integer narrowing may warn rather than fail for non-literals; tuple/record casts rebuild literals/accesses field-by-field to preserve evaluation order and structure shape; pointer compatibility for external functions is permissive in some cases; probe returns are forced to 64-bit integers.

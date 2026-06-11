# Research: sources/bpftrace/src/ast/passes/clang_parser.h

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/passes/clang_parser.h`
- Purpose: declares the parsed-C-definition state and Clang parse pass.
- Important symbols/config: `CDefinitions` stores macros, enum variant-to-value/name mapping, and enum-name-to-value-to-variant reverse mapping; `ClangParseError` is a generic parse failure type.
- Dependencies: pass framework and standard map containers.
- Integration role: this is the typed output consumed by passes like C macro expansion and potentially enum-resolution logic.
- Risks: `ClangParseError` is intentionally generic; detailed diagnostics stay on AST nodes / logs rather than in the error object.
- Study notes: `CDefinitions` only captures macro/enum data. Struct/field layouts are handled as side effects through `bpftrace.structs`, not stored in this state.

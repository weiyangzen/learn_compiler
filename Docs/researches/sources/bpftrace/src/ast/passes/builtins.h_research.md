# Research: sources/bpftrace/src/ast/passes/builtins.h

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/passes/builtins.h`
- Purpose: declares the builtin-validation/folding pass.
- Important symbols/config: only `CreateBuiltinsPass()`.
- Dependencies: pass framework.
- Integration role: minimal pass registration surface for the logic in `builtins.cpp`.
- Risks: none beyond the implementation it exposes.
- Study notes: header is intentionally thin; all semantics live in the cpp.

# Research: sources/bpftrace/src/ast/passes/macro_expansion.h

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/macro_expansion.h`
- Purpose: declares macro-expansion state and API.
- Important symbols: `MacroLookupError`, `MacroRegistry` as `State<"macro-registry">`, `expand_macro()`, `CreateMacroExpansionPass()`.
- Integration role: exposes reusable registry/one-off expansion helper for later passes such as map sugar and type transforms.
- Study note: comments clarify that recursive macros are not recursively expanded automatically; callers may need bounded re-expansion.

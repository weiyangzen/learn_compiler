# Research: sources/bpftrace/src/ast/passes/macro_expansion.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/macro_expansion.cpp`
- Purpose: builds a macro registry, validates definitions, expands macro calls/identifiers, and applies macro hygiene rules.
- Important symbols: `MacroLookupError`, `MacroRegistry::create()/lookup()`, `distance()` for overload-style matching, `MacroExpander`, `expand_macro()`, and `CreateMacroExpansionPass()`.
- Dependencies/integration: depends on AST cloning, `Visitor`, `ASTContext`, and pass state return of `MacroRegistry`; runs before later semantic passes so expanded AST is the canonical input.
- Risks/study notes: duplicate macro arg names are rejected separately for vars/maps; bare identifiers are intentionally not expanded in type contexts (`sizeof`, `offsetof`, `typeof`) unless passed as macro expression arguments; recursive expansion is blocked via `stack_`; hygiene renames local vars but forbids unhygienic map access unless passed explicitly.

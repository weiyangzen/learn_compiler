# Research: sources/bpftrace/src/ast/location.h

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/location.h`
- Purpose: defines lightweight `SourceLocation` plus richer linked `LocationChain` used across AST nodes and diagnostics.
- Important symbols/config: `SourceLocation::Position`, cursor mutation helpers (`advance_lines`, `advance_columns`, `trim`, `rewind_columns`), comparison operators, `Location` alias (`shared_ptr<LocationChain>`), and `LocationChain::Context` for parent/context messages.
- Dependencies: only standard library types plus forward declarations for `ASTSource`/`ASTContext`.
- Integration role: this is foundational infrastructure for parser-generated spans, error reporting, and expansion chains across passes.
- Risks: `SourceLocation` is mutable and publicly exposes `begin`/`end`; callers must preserve invariants manually. `LocationChain` stores parent/context messages as mutable streams, so diagnostics assembly depends on external discipline.
- Study notes: distinguish `SourceLocation` (plain span) from `Location`/`LocationChain` (span plus ancestry and contexts). Parser code mutates `SourceLocation`; later passes typically compose `Location`.

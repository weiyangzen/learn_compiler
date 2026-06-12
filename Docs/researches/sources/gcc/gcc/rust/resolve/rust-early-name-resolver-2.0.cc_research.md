# Research: sources/gcc/gcc/rust/resolve/rust-early-name-resolver-2.0.cc

## Purpose
This file implements the early phase of the new resolver. Its job is to collect top-level declarations, resolve imports and macro references, manage textual macro scope, and perform identifier-pattern to path-pattern disambiguation before the later resolver pass handles ordinary names.

## Important APIs/Data Structures
- `Early::go(AST::Crate&)`: main pass entry point.
- Import resolution helpers: `resolve_simple_import(...)`, `resolve_glob_import(...)`, `resolve_rebind_import(...)`, `build_import_mapping(...)`, and `finalize_*_import(...)`.
- Macro bookkeeping helpers: `insert_once(AST::MacroInvocation&, NodeId)` and `insert_once(AST::MacroRulesDefinition&)`.
- `TextualScope` stack implementing macro textual shadowing.
- Visitor overrides for macro rules, macro invocations, use declarations, use-tree lists, attributes, identifier patterns, modules, and blocks.

## Control Flow
`go(...)` first runs the `TopLevel` pass to seed item and import information, records whether the state is still dirty, pushes a top-level textual macro scope, visits the crate, then runs `IdentifierPathPass` over any recorded ambiguous identifier patterns. During visitation, macro rules are inserted into textual scope and into global mappings, macro invocations first try single-segment textual lookup and then path-based macro lookup, and `use` declarations are translated into `ImportPair` mappings and finalized into the name-resolution context or the prelude.

## Dependencies
The file relies on `TopLevel`, `NameResolutionContext`, `Analysis::Mappings`, `GlobbingVisitor`, identifier-path rewriting, attribute/builtin attribute metadata, diagnostics, and the default resolver traversal.

## Integration Points
This pass sits between top-level collection and later name resolution. Macro expansion consumes the macro mappings it produces, glob import finalization mutates the resolver context for later lookups, and `Late` depends on the resulting namespace state and usage mappings.

## Risks
The file contains several `TODO`, `FIXME`, and `HACK` markers around duplicate insertion, unresolved imports, rebind semantics, and identifier-pattern conversion. `offset_of!` is special-cased behind a flag, which is fragile policy in the resolver. The path-to-pattern rewrite also depends on early value lookup heuristics and explicitly bails out on function nodes.

## Test/Build Signals
This is an actively executed pass with many assertions and explicit Rust error codes (`E0429`, `E0431`, `E0433`, `E0659`). There are no local self-tests, so validation depends on resolver regression suites and macro/import-heavy compiler tests.

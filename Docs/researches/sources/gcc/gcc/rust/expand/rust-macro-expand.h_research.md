# Research: sources/gcc/gcc/rust/expand/rust-macro-expand.h

## Purpose
This header declares the shared types and orchestrator used by gccrs macro expansion. It defines configuration, capture containers for `macro_rules!` matching, scoped substitution storage, and the `MacroExpander` interface that coordinates builtin, declarative, and procedural macro expansion.

## Important APIs/Data Structures
`ExpansionCfg` carries recursion limit, tracing, test stripping, macro retention, and crate-name settings. `MatchedFragment` records a fragment identifier plus token offsets inside the invocation stream. `MatchedFragmentContainer` abstracts either a single metavariable capture or a repetition tree through `Kind`, `zero`, `metavar`, `add_fragment`, `get_single_fragment`, and `get_fragments`. `SubstitutionScope` manages a stack of fragment maps so nested matcher scopes and repetitions can be collected and then merged. `MacroExpander` exposes context tracking, fragment handoff, declarative matching, transcribing, proc-macro expansion helpers, and last-definition/last-invocation bookkeeping for diagnostics.

## Control Flow
The declared control model is stack-oriented. Matching pushes a `SubstitutionScope` frame, accumulates fragment captures, then pops a completed map. Expansion context is also stack-based through `push_context`, `peek_context`, and `pop_context`, letting the expander choose whether transcribed tokens are reparsed as items, statements, expressions, types, traits, impl items, or patterns.

## Dependencies
The header pulls in AST fragment/token types, parser support, macro AST nodes, name resolution, HIR mappings, token conversion, token collection, session/system support, and the libproc_macro bridge definitions.

## Integration Points
`MacroExpander` sits between early macro/name-resolution passes and later AST consumers. It uses `Analysis::Mappings` to look up macro definitions and proc-macro registrations and returns `AST::Fragment` objects that are inserted back into the crate or item stream.

## Risks
The interface exposes many moving parts: explicit context stacks, recursion-depth accounting, raw pointer maps for matched fragments, and helper templates for proc-macro expansion. Misuse would show up as wrong parse context, dangling fragment references, or incorrect repetition flattening. The header also signals unfinished areas such as `import_proc_macros`.

## Test/Build Signals
The API design makes recursion-limit tests, repetition-shape tests, duplicate-binding tests, and proc-macro registration tests especially relevant. Assertions on empty context stacks and fragment kind misuse provide immediate debug-time failure if callers violate the intended matching lifecycle.

# Research: sources/gcc/gcc/rust/resolve/rust-forever-stack.hxx

## Purpose
This file provides the template implementation for `ForeverStack<Namespace N>`. It encodes the actual persistent-scope behavior, single-name lookup, prelude handling, multi-segment path resolution, and debug traversal helpers used by the new resolver.

## Important APIs/Data Structures
- Core stack operations: `push(...)`, `pop()`, `peek()`, `cursor()`, `update_cursor(...)`, and `insert_*` methods.
- Namespace specializations: macros and labels use shadowable insertion; type and value stacks have `insert_variant(...)` specializations.
- Lookup helpers: `get(...)`, `get_lang_prelude(...)`, `get_from_prelude(...)`.
- Path-resolution machinery: `find_closest_module(...)`, `find_starting_point(...)`, `resolve_segments(...)`, `resolve_final_segment(...)`, and the three `resolve_path(...)` overload families.
- DFS and debug helpers: `dfs(...)`, `dfs_rib(...)`, `dfs_node(...)`, `as_debug_string()`, and `is_module_descendant(...)`.

## Control Flow
Pushes either descend into an existing child node or create a new one, while pops only move the cursor to the parent. Single-segment resolution first tries lexical lookup, then the language prelude, and for types also handles `crate`, `self`, `super`, and child-module fallback. Multi-segment resolution chooses a starting point based on mode or leading keywords, resolves intermediate segments by descending through child scopes or module-like items, and resolves the final segment in the destination rib with additional prelude and module fallback.

## Dependencies
The implementation depends on the declarations in `rust-forever-stack.h`, diagnostics, edition handling, `Analysis::Mappings`, path-segment unwrap helpers, `Rib`, and `Usage`/`Definition` mapping callbacks supplied by `NameResolutionContext`.

## Integration Points
`NameResolutionContext::resolve_path(...)` is largely a thin wrapper around this implementation. `Late` resolution, early import handling, builtin prelude lookup, and privacy-style descendant checks all rely on these template methods.

## Risks
The file contains many special cases, `HACK`, and `FIXME` notes, especially around impl-block handling, module fallback, and absence of self-tests. Resolver semantics are encoded partly by template specialization and partly by rib-kind checks, which is powerful but hard to audit. The algorithm also intentionally keeps all scope nodes alive, so memory use and accidental stale-state assumptions must be watched.

## Test/Build Signals
This is the hot path for new-resolution behavior and is full of assertions and debug tracing. There are no local unit tests; the file even ends with a comment asking for selftests, so confidence depends on broad resolver regression coverage.

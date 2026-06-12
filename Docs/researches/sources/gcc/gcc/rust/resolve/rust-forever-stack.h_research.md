# Research: sources/gcc/gcc/rust/resolve/rust-forever-stack.h

## Purpose
This header defines the persistent scope data structures used by the new resolver. It documents the forever-stack design, declares both `ForeverStackStore` and the namespace-specific `ForeverStack<N>` template, and introduces path-resolution helpers.

## Important APIs/Data Structures
- Long-form design commentary explaining why resolver scopes are preserved instead of destroyed on pop.
- `ForeverStackStore` and its nested `Node`, `Link`, DFS helpers, and per-namespace ribs.
- `ResolutionMode`: `Normal`, `FromRoot`, and `FromExtern`.
- `ResolutionPath`: normalized path representation with stripped lang-item prefix and helper predicates for `self`, `super`, `crate`, and `Self`.
- `ForeverStack<Namespace N>`: persistent namespace-specific stack with root, language prelude, extern prelude, cursor, insertion APIs, lookup APIs, and path-resolution APIs.

## Control Flow
The header describes the lifetime model: scopes are pushed as nodes in a tree, pops only move the cursor, and later passes revisit earlier nodes by moving the cursor back to those preserved scopes. `ResolutionPath` acts as the canonical input to the name lookup algorithm, while `ForeverStack` exposes insertion, single-name lookup, and path traversal entry points.

## Dependencies
This file depends on AST types, path utilities, `Rib`, `Namespace`, `Usage`/`Definition` wrappers, unwrap helpers for path segments, `optional.h`, `expected.h`, and it includes `rust-forever-stack.hxx` for template definitions.

## Integration Points
`NameResolutionContext` embeds four `ForeverStack` instances for values, types, macros, and labels. Later resolution, import finalization, builtin prelude setup, and privacy-related descendant checks all depend on the types declared here.

## Risks
The header is large and mixes API declarations with extensive prose and embedded Rust examples, which makes maintenance and tooling noisier. Because it includes the template implementation file directly, small API changes can trigger widespread rebuilds.

## Test/Build Signals
The file itself notes `FIXME: Can we add selftests?` in the template implementation that it includes. In practice this header is a core build dependency for the new resolver and relies on downstream compiler tests for validation.

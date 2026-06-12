# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-path.cc

## Purpose
`rust-hir-path.cc` implements the non-inline behavior for HIR path-related nodes. It handles construction, deep-copy semantics, and a few small query helpers for generic arguments, expression paths, type paths, and qualified paths.

## Important APIs/Data Structures
The file implements `GenericArgsBinding`, `ConstGenericArg`, `GenericArgs`, `PathExprSegment`, `PathPattern`, `PathInExpression`, `TypePathSegment`, `TypePathSegmentGeneric`, `TypePathFunction`, `TypePathSegmentFunction`, `TypePath`, `QualifiedPathType`, `QualifiedPathInExpression`, and `QualifiedPathInType`. Important owned structures are vectors of lifetimes, types, binding args, const args, and path segments. `Analysis::NodeMapping` and `location_t` are threaded through most node constructors to preserve analysis identity and source locations.

Key APIs include `GenericArgs::is_empty`, `PathPattern::iterate_path_segments`, `PathInExpression::is_self`, `QualifiedPathType::trait_has_generic_args`, and `QualifiedPathType::get_trait_generic_args`. The copy constructors and assignment operators are also central because many of these types own nested `unique_ptr<Type>` or `unique_ptr<Expr>` members.

## Control Flow
Most runtime flow is ownership management. Constructors move vectors and owned children into place. Copy constructors and assignments rebuild owned vectors by iterating source containers and cloning element types. Query helpers then branch on structural shape: `PathInExpression::is_self` first checks that the path is a single segment and then compares the final segment text to the Rust `self` keyword; `trait_has_generic_args` first verifies the presence of an `as` clause, then checks whether the final trait segment is a generic segment before downcasting and inspecting its argument list.

`PathPattern::iterate_path_segments` is the main traversal helper in this file. It runs a callback across segments and exits early when the callback returns `false`, which gives callers a controlled linear traversal primitive without exposing a more complex visitor.

## Dependencies
The file includes `rust-hir-path.h`, `optional.h`, and `rust-hir-bound.h`. Through those declarations it depends on types, expressions, lifetimes, language-item enums, keyword constants, and HIR mapping/location infrastructure. It also uses `std::function` for callback-based traversal and `rust_assert` for invariant checks on qualified-path access.

## Integration Points
Path nodes integrate with both expression HIR and type HIR. `ConstGenericArg` references expression nodes, while generic bindings and type-path segments reference type nodes. Qualified paths bridge a base type plus optional trait qualification to either expression or type contexts. This makes the file a key adapter between name lookup syntax, generic arguments, and later semantic resolution.

## Risks
As in `rust-hir-item.cc`, several assignment operators rebuild vectors without an obvious `clear()` before appending clones, notably in `TypePathFunction`, `TypePath`, and `QualifiedPathInType`. Repeated assignment could therefore accumulate stale segments or inputs instead of replacing them. `ConstGenericArg::operator=` also returns by value rather than by reference, which is unusual for assignment and can lead to unnecessary copies or surprising semantics.

The helper methods rely on structural invariants enforced by `rust_assert` and manual `static_cast`, especially around generic qualified trait segments. If callers violate those invariants in release-oriented builds, behavior could become fragile.

## Test/Build Signals
No tests are present in the listed file. The build signal is that this translation unit provides the concrete copy/query behavior behind path declarations and therefore must compile cleanly with type, expression, and bound subsystems. The presence of small structural helpers and several manual clone loops suggests this code is more likely validated indirectly by parser/resolution tests than by file-local unit tests.

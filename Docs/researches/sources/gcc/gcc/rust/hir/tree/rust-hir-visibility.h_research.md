# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-visibility.h

## Purpose
This header defines the HIR representation of Rust item visibility, including private, public, restricted-path, and explicit error states.

## Important APIs/Data Structures
`Visibility` is a small value-type struct with `VisType`, an optional `HIR::SimplePath`, and `location_t`.
It exposes `is_error`, `is_public`, `is_restricted`, `create_error`, `get_vis_type`, `get_path`, `to_string`, and `get_locus`.

## Control Flow
There is minimal runtime flow. Visibility values are constructed, queried by predicates, and formatted by `to_string`. Restricted visibility uses `SimplePath` as the owned path payload, and `get_path` asserts the visibility is not in an error state before returning the path.

## Dependencies
The file depends on `rust-hir-simple-path.h`.

## Integration Points
Item-level HIR nodes elsewhere can store this type to represent `pub`, `pub(crate)`, `pub(in path)`, or invalid visibility syntax.
Because the payload is a `SimplePath`, this file integrates with path lowering but intentionally avoids the heavier generic-aware path machinery.

## Risks
`get_path` only checks `!is_error()`, not whether the visibility is actually restricted, so callers need to respect the intended state machine.
The reduced `SimplePath` payload is appropriate for visibility scopes but loses richer path syntax by design.

## Test/Build Signals
This header has no direct tests. Confidence comes from successful compilation of item declarations and diagnostics that stringify visibilities.
Its compact size means most regressions would likely show up quickly as wrong formatting or incorrect restricted-visibility handling.

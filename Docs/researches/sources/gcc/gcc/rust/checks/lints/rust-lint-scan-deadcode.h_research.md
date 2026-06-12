# Research: sources/gcc/gcc/rust/checks/lints/rust-lint-scan-deadcode.h

## Purpose
Defines the second stage of dead-code linting: scan HIR items and emit warnings for non-public symbols and fields not present in the live-symbol set produced by `MarkLive`.

## Important APIs/data structures
- `class ScanDeadcode : public MarkLiveBase`.
- `static void Scan(HIR::Crate&)` is the only public API. It computes `live_symbols` by calling `Analysis::MarkLive::Analysis(crate)` and then visits crate items.
- Visitor overrides cover `Function`, `StructStruct`, `TupleStruct`, `ImplBlock`, and `Module`.
- Private state stores `std::set<HirId> live_symbols`, `Resolver::Resolver *resolver`, and `Analysis::Mappings &mappings`.
- `should_warn(HirId)` is the only helper and simply checks for absence from the live set.

## Control flow
- `Scan` performs mark-live first, then constructs `ScanDeadcode` with the resulting set and visits every crate item.
- `visit(Function)` warns on non-public, non-underscore-prefixed functions missing from `live_symbols`. Impl functions are warned only when their enclosing impl has no trait ref, producing a different message.
- `visit(StructStruct)` has two branches:
  - if the struct itself is dead and non-public, emit a “never constructed” warning;
  - otherwise, inspect each non-public field and warn if a field is not live.
- `visit(TupleStruct)` only warns on unconstructed tuple structs and intentionally skips per-field diagnostics.
- `visit(ImplBlock)` and `visit(Module)` recurse into contained items.

## Dependencies
- HIR full declarations and mappings.
- `MarkLive` for reachability analysis.
- Resolver and diagnostics helpers.

## Integration points
- This header directly composes with `MarkLive`, making dead-code linting a two-pass system: discover liveness, then emit warnings.
- Uses `mappings.is_impl_item` and `lookup_associated_impl` to distinguish standalone from inherent impl methods.

## Risks
- Warning policy is intentionally incomplete; comments mention missing checks for visibility nuances and attributes such as `#[allow(dead_code)]`.
- Public items are blanket-exempt even if unreachable.
- Tuple struct fields are not linted.
- The class stores `resolver` but the shown implementation does not use it, suggesting either future work or stale state.

## Test/build signals
- Warning texts are stable anchors: `function is never used`, `associated function is never used`, `struct is never constructed`, and `field is never read`.
- Tests should distinguish inherent impl methods from trait impl methods and public from private items.

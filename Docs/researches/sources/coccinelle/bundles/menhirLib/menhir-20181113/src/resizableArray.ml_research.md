# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/resizableArray.ml

## Purpose
This module implements mutable resizable arrays with distinct logical size, physical capacity, default fill value, and initialization policy for newly exposed logical slots.

## Important APIs/Data Structures
- `type 'a t = { default; init; mutable size; mutable table }`
- Constructors: `make`, `make_`
- Core mutators/accessors: `length`, `resize`, `get`, `set`, `push`, `pop`, `default`
- Internal helpers: `grow` and `shrink`

## Control Flow
- `make` normalizes zero capacity to one so later doubling always increases capacity.
- `resize` delegates to `shrink` or `grow`; shrinking overwrites released slots with `default`, while growing reallocates if needed and fills new logical slots via `init`.
- `push` is a specialized fast path that avoids calling `init` for the newly appended slot because the caller supplies the value immediately.
- `pop` decrements logical size, returns the removed value, and resets the vacated slot to `default`.

## Dependencies
- Uses only the OCaml standard `Array` module and assertions.
- No dependencies on the rest of Menhir, making it a standalone utility.

## Integration Points
- Suitable for compiler data structures that need amortized growth but want tighter control than lists.
- The separate `init` callback makes it useful when newly visible indices must carry meaningful derived values instead of a constant default.

## Risks
- Bounds checking is only via `assert`, so invalid indices become unchecked in optimized builds if assertions are disabled.
- Capacity never shrinks automatically; long-lived arrays can retain oversized backing storage.
- `default` is semantically unimportant for live elements but is stored into dead slots, so mutable defaults may surprise callers.

## Test/Build Signals
- Comments spell out the amortized doubling strategy and the distinction between logical and physical sizes.
- Straightforward imperative implementation with localized mutation suggests easy unit testing, though no tests are embedded here.

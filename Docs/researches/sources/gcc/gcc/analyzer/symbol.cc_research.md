# Research: sources/gcc/gcc/analyzer/symbol.cc

## Purpose
Implements the single out-of-line helper for `ana::symbol`: a deterministic comparison routine based on symbol IDs. This keeps the comparison logic centralized and available only when the analyzer is enabled.

## Important APIs/data structures
- `int symbol::cmp_ids (const symbol *sym1, const symbol *sym2)`
- `symbol::get_id ()` from the header is the only data accessed

## Control flow
The implementation is a direct subtraction after widening to `long`:
1. Read both symbol IDs.
2. Cast them to `long`.
3. Return the arithmetic difference.

There are no branches, side effects, or fallback paths.

## Dependencies
- Includes `analyzer/common.h`
- Includes its own declaration header `analyzer/symbol.h`
- Entire implementation is gated by `#if ENABLE_ANALYZER`

## Integration points
- Serves any analyzer component that wants stable ordering of symbols for dumps, sorting, or deterministic traversal
- Complements richer comparison logic in `svalue.cc`, where many cases reduce to comparing embedded regions or IDs

## Risks
- The function expresses ordering only, not equality semantics beyond identical IDs
- It assumes ID differences fit comfortably in `long`; practical GCC IDs are expected to, but the implementation is still arithmetic rather than comparator-style branching
- Because it is only compiled under `ENABLE_ANALYZER`, non-analyzer builds get no coverage here

## Test/build signals
- Extremely small implementation with low build risk
- No local assertions or diagnostics
- Any regression would most likely surface indirectly as nondeterministic dump ordering or sort instability in analyzer tests

# Research: sources/gcc/gcc/range.h

## Purpose
`range.h` is a lightweight convenience header for constructing frequently used integer truth/sign ranges. It declares the out-of-line positive/negative helpers from `range.cc` and defines inline constructors for boolean true, false, and “either” ranges.

## Important APIs/Data Structures
- Declarations:
  - `int_range<2> range_positives(tree type);`
  - `int_range<2> range_negatives(tree type);`
- Inline helpers:
  - `range_true(tree type = boolean_type_node)`: singleton true range `[1,1]`
  - `range_false(tree type = boolean_type_node)`: singleton false range `[0,0]`
  - `range_true_and_false(tree type = boolean_type_node)`: boolean domain covering both outcomes
- The helpers construct `int_range<1>` objects using `TYPE_PRECISION(type)` and `wi::zero` / `wi::one`.

## Control Flow
- All inline helpers are direct constructors with no external state.
- `range_true_and_false` has one branch:
  - if precision is `1`, it returns default `int_range<1>(type)`, which represents the full one-bit domain
  - otherwise it explicitly returns `[0,1]`
- Default arguments route the boolean helpers to `boolean_type_node`, making them frictionless for common predicate reasoning.

## Dependencies
- Requires `int_range`, `tree`, `boolean_type_node`, and `wi` helpers to be visible before inclusion.
- Depends on GCC type metadata via `TYPE_PRECISION`.
- Works in tandem with the implementations in `range.cc`.

## Integration Points
- These constructors are utility entry points for range folding, condition evaluation, and any pass that needs canonical truth-value ranges.
- The inline form makes the boolean helpers cheap to call from performance-sensitive analysis code.
- The header complements `range-op.h`: `range.h` provides reusable seed ranges, while `range-op.h` defines transformation semantics over them.

## Risks
- The header assumes GCC’s boolean and integer range conventions: callers must distinguish a full boolean range from a varying range of a wider integer type.
- Because the functions are inline, behavioral changes here would be replicated into many translation units and can subtly affect optimizer reasoning.
- Like `range.cc`, this header relies on callers using sensible integral/boolean `tree` types.

## Test/Build Signals
- No local tests exist.
- Since most functions are inline, compile coverage across many GCC objects is the primary build signal.
- Regressions would likely appear in optimizer tests involving conditions, boolean SSA values, or truth-range simplification.

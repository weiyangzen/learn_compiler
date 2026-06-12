# Research: sources/gcc/gcc/rust/util/rust-operators.h

## Purpose
This header centralizes enum definitions for unary, arithmetic/logical, comparison, lazy-boolean, and compound-assignment operators in the Rust frontend.

## Important APIs/data structures
- `enum class NegationOperator`
- `enum class ArithmeticOrLogicalOperator`
- `enum class ComparisonOperator`
- `enum class LazyBooleanOperator`
- `enum class CompoundAssignmentOperator`
- Comments annotate most values with the corresponding standard library trait or method name.

## Control flow
- No executable logic exists in the header.
- The enum definitions provide a normalized operator vocabulary for later passes and for helper layers like `rust-lang-item.cc`.

## Dependencies
- No includes are required.

## Integration points
- `rust-lang-item.{h,cc}` convert these operator enums into trait/lang-item lookups.
- Parser, HIR construction, and semantic analysis can all use the same operator categories without passing raw tokens around.

## Risks
- `CompoundAssignmentOperator` duplicates much of `ArithmeticOrLogicalOperator`; keeping those enums semantically aligned requires manual discipline.

## Test/build signals
- No tests are embedded.
- Strong typing via `enum class` helps prevent accidental cross-use at compile time.

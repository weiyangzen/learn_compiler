# Research: sources/gcc/gcc/rust/typecheck/rust-tyty-region.h

## Purpose
Defines the compact lifetime/region value object used by Rust type checking, substitution, and variance analysis to represent resolved and unresolved lifetimes.

## Important APIs/Data Structures
- `Region`: stores `index`, `debruijn_index`, and a private `Variant` enum.
- Factory constructors: `make_static`, `make_early_bound`, `make_late_bound`, `make_named`, `make_anonymous`, `make_erased`.
- Query helpers: `is_static`, `is_early_bound`, `is_late_bound`, `is_named`, `is_anonymous`, `get_index`.
- `shift_down()` increments the De Bruijn depth for nested binders.
- `as_string()` formats the region for debugging/diagnostics.

## Control Flow
- The type is immutable-by-construction aside from `shift_down()`.
- Users build regions through the static factories, then pass them through substitution or variance visitors which branch on the variant predicates.

## Dependencies
- This header relies on basic runtime support such as `uint8_t`, `uint16_t`, `uint32_t`, `size_t`, `std::string`, `std::to_string`, and `rust_unreachable()` from transitive includes in the surrounding build.

## Integration Points
- `RegionParamList` in substitution code stores vectors of `Region`.
- `TypeCheckContext` resolves HIR lifetimes into `Region` values.
- Variance analysis visitors inspect early- and late-bound regions to generate constraints or free-region sets.

## Risks
- The `NAMED` branch in `as_string()` appears to omit a closing `)` in the formatted string, which can mislead debug output.
- The header does not include its own standard library dependencies explicitly, so it assumes surrounding include order remains stable.

## Test/Build Signals
- No direct tests live here.
- Correctness is indirectly signaled by lifetime resolution, variance analysis, and diagnostics that print region names.

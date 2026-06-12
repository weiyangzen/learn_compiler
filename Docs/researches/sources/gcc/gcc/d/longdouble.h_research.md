# Research: sources/gcc/gcc/d/longdouble.h

## Purpose
`longdouble.h` declares the D frontend's lightweight `longdouble` wrapper used to manipulate target `real` values without including GCC's full `real.h` in frontend-facing code. It exposes conversions, arithmetic, comparison, and normalization operations while hiding the backend `real_value` storage representation.

## Important APIs/data structures
- `struct longdouble`: opaque storage wrapper with inline accessors `rv()` that reinterpret the object as a `real_value`.
- Assignment template `operator=` and `set(...)` overloads for `real_value`, signed/unsigned integers, and `bool`.
- Conversion APIs: `to_bool`, `to_int`, `to_uint`, plus implicit cast operators to 32/64-bit signed/unsigned integers and `bool`.
- Arithmetic APIs: `add`, `sub`, `mul`, `div`, `mod`, `neg`, plus corresponding operators.
- Comparison APIs: `cmp`, `equals`, and the relational/equality operators built on top of them.
- `normalize()`: rounds/adjusts the stored value to target-supported precision.
- `realvalue[(2 + (16 + sizeof (long)) / sizeof (long))]`: fixed-size backing storage chosen to be large enough for `REAL_VALUE_TYPE` without exposing backend headers.
- `volatile_longdouble` typedef and `ldouble(T)` helper for explicit construction.

## Control flow
This header mostly exposes interface shape rather than implementation. The inline control flow is simple:
- assignments delegate to `set`;
- arithmetic and comparison operators delegate to named member functions;
- conversions call `to_int`, `to_uint`, or `to_bool`.

The more important architectural flow is that frontend code can pass `longdouble` values around in unions and AST nodes without requiring a visible `real_value` definition. Out-of-line implementations elsewhere perform the actual backend-aware operations.

## Dependencies
- Forward declarations of `struct real_value` and `class Type`.
- Fixed-width integer types (`int32_t`, `int64_t`, `uint32_t`, `uint64_t`) from the broader build environment.
- External implementations of every non-inline member function.

## Integration points
- Serves as the frontend/backend bridge for D `real`, imaginary, and complex constant handling.
- The no-constructor design is explicitly meant to support union embedding in frontend data structures.
- `normalize()` is where target floating-point precision policy is enforced on frontend-visible values.

## Risks
- The class relies on layout punning between `longdouble` and `real_value`; any backend representation size change must stay within the fixed storage allotment.
- Because constructors are intentionally absent, initialization discipline is entirely manual.
- Implicit conversion operators make the type convenient but can hide narrowing/truncation sites.
- Header comments explicitly acknowledge the storage trick as a workaround; it is inherently coupled to backend internals even though the backend header is not included.

## Test/build signals
- This header is exercised indirectly by constant folding, semantic evaluation, and code generation for D floating-point literals and compile-time arithmetic.
- Regressions typically appear as wrong constant values, target-specific precision drift, or crashes when `longdouble` is stored in unions/AST nodes.
- Build breakage is more likely from changed `real_value` size or missing out-of-line definitions than from this header itself.

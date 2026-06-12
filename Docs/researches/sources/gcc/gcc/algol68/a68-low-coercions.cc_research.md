# Research: sources/gcc/gcc/algol68/a68-low-coercions.cc

## Purpose
`a68-low-coercions.cc` lowers Algol 68 coercions into explicit GCC tree transformations. It covers dereferencing, uniting into unions or `ROWS`, rowing arrays/scalars into row descriptors, widening across numeric/bit/row families, voiding, proceduring of jumps, and deproceduring calls.

## Important APIs and data structures
- `a68_lower_dereferencing`, `a68_lower_uniting`, `a68_lower_rowing`, `a68_lower_widening`, `a68_lower_voiding`, `a68_lower_proceduring`, `a68_lower_deproceduring`.
- Union helpers from `a68.h`: `a68_union_value`, `a68_union_cunion`, `a68_union_overhead`, `a68_union_alternative`, `a68_union_set_overhead`, `a68_union_translate_overhead`.
- Row/multiple helpers: `a68_rows_value`, `a68_row_value`, `a68_row_elements_type`, `a68_multiple_*`.
- Procedure helpers: `a68_make_anonymous_routine_decl`, `a68_push_function_range`, `a68_pop_function_range`.

## Control flow
- Dereferencing simply lowers the operand then applies `a68_low_deref`.
- Uniting has three major paths:
- `MOID(p) == M_ROWS`: convert row values or union-of-row values into lightweight `ROWS` descriptors, including a runtime-unreachable fallback if no union alternative matches.
- coercend already is a union: translate overhead from source union mode into destination union mode, copy the active payload with `memcpy`, and return the wider union value.
- plain value into union: call `a68_union_value`.
- Rowing either wraps a scalar into a one-element row or promotes an `n`-dimensional row into an `n+1`-dimensional row; for `REF` modes it preserves nil semantics by producing a conditional null pointer result.
- Widening handles numeric casts to real, real-to-complex construction, and `BITS -> []BOOL` expansion by allocating a row of booleans and storing one element per bit.
- Voiding sequences the operand for side effects then yields `EMPTY`.
- Proceduring wraps a jump body in an anonymous routine and returns its address; deproceduring normalizes pointer-vs-direct function expressions and emits a zero-argument call.

## Dependencies
- GCC tree building/folding plus function/type helpers.
- `a68.h` for almost every mode-specific helper, allocation helper, row/union representation helper, and location/runtime support.

## Integration points
- Called by generic tree lowering when parser annotations identify strong/weak coercions in the AST.
- Connects union layout rules from `a68-low-moids.cc` with runtime row descriptors from `a68-low-multiples.cc`.
- Procedure coercions feed into declaration/routine-lowering logic elsewhere.

## Risks
- Union-to-union widening assumes the destination union payload storage is large enough and copies bytes with `memcpy`; correctness depends on stable field ordering and compatible alternative layout.
- `ROWS` coercion from union alternatives dispatches by overhead values and emits `A68_LIBCALL_UNREACHABLE` if no alternative matches, so stale overhead encoding would fail at runtime.
- `BITS -> []BOOL` widening always allocates on the stack with `alloca`; very wide bitsets can inflate frame usage.
- Rowing of references depends on manual nil preservation logic and could be fragile around addressable temporaries.

## Test/build signals
- Fatal unsupported widening paths call `fatal_error`.
- Many assumptions are defended by `gcc_assert`, especially around complex-type pairing and union/row expectations.
- Correct build behavior shows up when generated trees gimplify cleanly and union/row consumers can read the produced descriptors.

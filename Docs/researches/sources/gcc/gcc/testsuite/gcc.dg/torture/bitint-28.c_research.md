# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-28.c

## Purpose
- Instantiates a shared builtin arithmetic overflow test template for `_BitInt(19)`.
- Checks overflow-aware arithmetic behavior at a small signed width with explicit minimum and maximum bounds.

## Important APIs/Data Structures
- Includes `../../c-c++-common/torture/builtin-arith-overflow-1.h`
- `TESTS(_BitInt(19), (-262143wb - 1), 262143wb)` expands the concrete test bodies.
- Macro `U(s, op) op` selects the operation form used by the template.

## Control Flow
- The included template generates test functions before `main`.
- `main` re-expands `TESTS(...)` after redefining `T` so each generated test function is called.

## Dependencies
- GNU C23 mode.
- Shared testsuite template header for overflow checks.
- `target bitint`.

## Integration Points
- This source is mostly a thin adapter between `_BitInt(19)` and the common overflow harness.
- It allows the shared header to exercise GCC overflow builtins on nonstandard widths without duplicating code.

## Risks
- Because behavior is macro-generated, failures can come from template assumptions about integer promotions.
- Small custom widths are prone to off-by-one min/max handling errors.

## Test/Build Signals
- `dg-do run` with `-std=gnu23`.
- No local width guard; assumes `_BitInt(19)` is available when `bitint` is enabled.
- Expensive optimization and LTO runs may be skipped.

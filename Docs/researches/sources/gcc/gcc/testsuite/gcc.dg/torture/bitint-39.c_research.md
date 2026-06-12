# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-39.c

## Purpose
- Reuses the mixed-type overflow case matrix from `bitint-38.c` but changes the shared harness mode with `#define OVFP`.
- The local source strongly suggests this variant exercises overflow-predicate style checks rather than the non-`OVFP` path.

## Important APIs/Data Structures
- `#define OVFP`
- Includes `../../c-c++-common/torture/builtin-arith-overflow.h`
- Same `WTYPE` and `TESTS` case matrix as `bitint-38.c`

## Control Flow
- The `OVFP` macro is set before including the common header, so the header expands a different family of tests from the same case list.
- `main` redefines `T` to call all generated functions and expands `TESTS`.

## Dependencies
- `__BITINT_MAXWIDTH__ >= 575`
- GNU C23 mode
- Shared overflow harness header

## Integration Points
- Companion to `bitint-38.c`; together they validate two shared overflow harness modes against identical mixed-type inputs.
- Helps distinguish bugs in overflow-result computation from bugs in overflow-predicate reporting.

## Risks
- The exact effect of `OVFP` lives in the included header, so local intent is clear but implementation details are external.
- Mixed-type overflow classification remains highly sensitive to promotions and signedness.

## Test/Build Signals
- `dg-do run` with `target bitint`.
- Built under `-std=gnu23`.
- Expensive optimization and LTO skips are configured.

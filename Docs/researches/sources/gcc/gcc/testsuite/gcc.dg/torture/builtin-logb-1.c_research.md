# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-logb-1.c

## Purpose
Checks constant folding of `logb`, `ilogb`, and `significand` on exact powers, fractions, signed zeros, infinities, and NaNs.

## Important APIs/Data Structures
`TESTIT` validates floating results with sign preservation, `TESTIT2` validates integer results for `ilogb`, and `TESTIT3` checks special-value propagation and sign. `CKSGN_*` ensures zero-sign correctness is not lost.

## Control Flow
`foo` first runs a large set of radix-two-only exact cases for `logb` and `ilogb`, then common cases for `significand`, and finally special-value propagation checks for `logb` and `significand`. `main` simply calls `foo`.

## Dependencies
The file depends on builtin classification and sign helpers, infinity support, and target-specific math flags on some platforms. It also uses `__FLT_RADIX__` to guard radix-sensitive identities.

## Integration Points
This regression covers the optimizer’s builtin folder for exponent/significand-style functions, which are easy to mishandle around signed zeros and special values.

## Risks
The exact expected values depend on radix-two semantics for much of the file. The `ilogb` cases are also sensitive to how special values are represented and diagnosed on different targets.

## Test/Build Signals
`dg-do link` indicates a compile/link oracle, but the source contains direct `link_error` checks within `foo`, so successful behavior still depends on the folded results matching expectations. Target options again signal known dependencies on FP format behavior.

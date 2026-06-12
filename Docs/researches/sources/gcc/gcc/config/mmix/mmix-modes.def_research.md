# Research: sources/gcc/gcc/config/mmix/mmix-modes.def

## Purpose
This file defines MMIX-specific condition-code machine modes. It extends GCC’s mode system so the MMIX backend can encode different comparison-result semantics for signed, unsigned, floating-point equality, floating-point ordering, and floating-point relational comparisons.

## Important APIs/data structures
- `CC_MODE (CC_UNS)`: unsigned integer comparison results using `CMPU`.
- `CC_MODE (CC_FP)`: non-equality floating-point comparisons using `FCMP`/`FCMPE`.
- `CC_MODE (CC_FPEQ)`: floating-point equality comparisons using `FEQL`/`FEQLE`.
- `CC_MODE (CC_FUN)`: floating-point unordered tests using `FUN`/`FUNE`.
- The file’s “data structures” are really mode declarations consumed by GCC’s machine-mode generator.

## Control flow
The control flow is declarative:
1. GCC’s mode-generation machinery reads this `.def` file.
2. It synthesizes machine-mode enumerators and tables for the declared MMIX condition-code modes.
3. MMIX backend logic then chooses among these modes to pair compare instructions with compatible branch or conditional-set instructions.

## Dependencies
- Depends on GCC’s machine mode definition infrastructure.
- Semantically depends on MMIX compare instruction behavior described in the comments and consumed by backend code such as comparison-mode selection.

## Integration points
- Backend integration with MMIX compare lowering and condition handling.
- Likely paired with routines such as `mmix_select_cc_mode`, `mmix_reversible_cc_mode`, and `mmix_gen_compare_reg`, which are declared in `mmix-protos.h`.

## Risks
- Condition-mode mismatches would break compare/branch correctness in subtle ways, especially for floating-point equality and unordered cases.
- Since the file is declarative, errors may not be obvious until generated backend tables or compare patterns start disagreeing.

## Test/build signals
- Successful mode generation and backend compilation are first-order signals.
- Functional compiler tests should cover signed vs unsigned integer compares, floating-point equality, relational compares, and unordered NaN-sensitive cases to validate each CC mode.

# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/zt0_state_2.c

## Purpose
This file checks type compatibility rules for ZT0-aware function declarations. It distinguishes invalid redeclarations that drop or change ZT0 participation from valid spellings that list ZA and ZT0 in different orders but keep the same effective state contract.

## Important APIs/Data Structures
- The tested attribute vocabulary is `__arm_inout("za"), __arm_inout("za", "zt0"), __arm_inout("zt0"), __arm_in("zt0"), __arm_inout("zt0", "za"), __arm_out("zt0"), __arm_preserves("zt0")`.
- There are `6` expected conflicting-type diagnostics and several explicit `valid_*` redeclaration pairs.
- The file uses only keyword-style attributes, which isolates the C/C++ type system path from the C++11 attribute parser used in the ZA-only diagnostics.

## Control Flow
The first half is a negative matrix: each `invalid_*` symbol is redeclared with a different ZT0/ZA state contract and must trigger `conflicting types`. The second half is a positive matrix showing that split vs combined `__arm_inout` spellings and ZA/ZT0 order permutations normalize to the same type.

## Dependencies
- No headers or helper functions are needed.
- The test relies entirely on line-local `dg-error` expectations.

## Integration Points
This integrates declaration canonicalization and type comparison for multi-state Arm attributes. It is particularly useful because ZA and ZT0 order normalization is easy to regress in canonical type building.

## Risks
It is a pure semantic test, so it says nothing about generated code once types have been accepted. Coverage is also confined to `inout`-heavy cases rather than every `in`/`out`/`preserves` permutation.

## Test/Build Signals
- Diagnostic expectations: 6 errors, 0 warnings, 0 messages, 0 `dg-bogus` guards, and 0 xfail markers.
- Build-shaping options are embedded in the source via `// { dg-options "" }`.

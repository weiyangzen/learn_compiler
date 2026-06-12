# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-10.c

## Purpose
This file validates `branch-cost` override behavior for LP64 s390 compilation when the command-line baseline is `-mbranch-cost=1`. It proves that per-function attributes and pragmas can switch selected functions to `branch-cost=2`, restore the original `1`, and resolve repeated settings by honoring the final occurrence.

## Important APIs/Data Structures
- `__attribute__ ((target ("branch-cost=1")))` and `__attribute__ ((target ("branch-cost=2")))`.
- `#pragma GCC target ("branch-cost=...")` with `#pragma GCC reset_options`.
- DejaGnu assembly assertions on `bc1` and `bc2`.
- Empty test functions that act as containers for compiler option state.

## Control Flow
`fn_default_start` establishes the expected `bc1` baseline. Attribute-driven declarations then test an unchanged default, an override to `bc2`, and duplicate-option strings in both orders (`2,1` and `1,2`) to validate precedence. The pragma section repeats the same matrix and explicitly resets option state between blocks so subsequent functions must return to `bc1`. The latter part of the file also combines pragmas and attributes to confirm consistent precedence across both mechanisms.

## Dependencies
- GCC s390 LP64 support with `branch-cost` target-option parsing.
- DejaGnu runner and `scan-assembler`.
- `-save-temps -mdebug` assembly annotations.
- `target_attribute` effective-target support.

## Integration Points
- Complements the paired LP64 `branch-cost` test that starts from a `bc2` baseline.
- Exercises the generic per-function target-option merge machinery used by the s390 backend.
- Shares the same annotation scheme as the rest of `gcc.target/s390/target-attribute`.

## Risks
- The test checks option-state propagation, not optimization quality tied to branch-cost heuristics.
- Marker-format changes can break the test without any semantic regression.
- Copy-heavy structure increases the chance of stale function names or mismatched expected markers.
- Because it is assemble-only, linker or runtime interactions are intentionally out of scope.

## Test/Build Signals
- Gate: LP64 s390 only.
- Baseline flags include `-m64 -mbranch-cost=1`.
- Passing assembly shows `bc1` on default/reset functions and `bc2` where explicitly requested.
- A mismatch indicates precedence, scope reset, or per-function option cloning has regressed.

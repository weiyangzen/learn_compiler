# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/cond_xorsign_2.c

## Purpose
- Compiles a focused AArch64 SVE vectorization testcase and validates that GCC lowers the source pattern to the intended SVE form.
- This file belongs to the `cond_xorsign` conditional-operation family, so the core requirement is that GCC fuse a predicated select-with-operation pattern instead of materializing a separate `sel` or redundant moves.

## Important APIs/Data Structures
- The source is minimal, so this aspect is expressed indirectly through its DejaGNU directives and small loop or intrinsic kernel.

## Control Flow
- Validation is externalized into `dg-final` scan directives, so the observable control flow is “compile, dump, then pattern-match” rather than execute-and-compare.

## Dependencies
- DejaGNU mode directives: `compile`.
- Compilation options encoded in the testcase: `-O2 -msve-vector-bits=128 --param aarch64-autovec-preference=sve-only`.
- Header/source dependencies visible in the file: `cond_xorsign_1.c`.

## Integration Points
- The file integrates with `cond_xorsign_1.c` through a direct `#include`, reusing the same function and macro definitions instead of linking a separate object file.
- It plugs into GCC’s AArch64 SVE vectorizer testsuite as one member of a numbered family, where nearby siblings vary predicate type, constant form, width, or operation while keeping the same semantic motif.

## Risks
- The test is tightly coupled to current code-generation spelling, so harmless backend reshaping could fail the scan even when semantics stay correct.
- The direct source inclusion model means edits to the paired implementation file can silently change this test’s behavior without any explicit dependency declaration beyond the include line.
- Many checks are negative scans for fallback instructions such as `sel`, `mov`, or `movprfx`, so the testcase is guarding both correctness and code-quality regressions.

## Test/Build Signals
- Assembler-level pass criteria are encoded through 10 `scan-assembler*` directives, checking for exact SVE mnemonics, forbidden fallback sequences, or expected instruction counts.

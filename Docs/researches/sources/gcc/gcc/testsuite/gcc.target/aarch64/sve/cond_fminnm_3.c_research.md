# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/cond_fminnm_3.c

## Purpose
- Compiles a focused AArch64 SVE vectorization testcase and validates that GCC lowers the source pattern to the intended SVE form.
- This file belongs to the `cond_fminnm` conditional-operation family, so the core requirement is that GCC fuse a predicated select-with-operation pattern instead of materializing a separate `sel` or redundant moves.

## Important APIs/Data Structures
- Macro-generated coverage is driven by `FN`, which expands the same source shape over multiple types or operation variants.
- Compiler builtins referenced explicitly: `__builtin_fmin`.

## Control Flow
- Validation is externalized into `dg-final` scan directives, so the observable control flow is “compile, dump, then pattern-match” rather than execute-and-compare.

## Dependencies
- DejaGNU mode directives: `compile`.
- Compilation options encoded in the testcase: `-O2 -ftree-vectorize -ffast-math`.
- Header/source dependencies visible in the file: `cond_fmaxnm_3.c`.

## Integration Points
- The file integrates with `cond_fmaxnm_3.c` through a direct `#include`, reusing the same function and macro definitions instead of linking a separate object file.
- It plugs into GCC’s AArch64 SVE vectorizer testsuite as one member of a numbered family, where nearby siblings vary predicate type, constant form, width, or operation while keeping the same semantic motif.

## Risks
- The test is tightly coupled to current code-generation spelling, so harmless backend reshaping could fail the scan even when semantics stay correct.
- The direct source inclusion model means edits to the paired implementation file can silently change this test’s behavior without any explicit dependency declaration beyond the include line.
- Many checks are negative scans for fallback instructions such as `sel`, `mov`, or `movprfx`, so the testcase is guarding both correctness and code-quality regressions.

## Test/Build Signals
- Assembler-level pass criteria are encoded through 17 `scan-assembler*` directives, checking for exact SVE mnemonics, forbidden fallback sequences, or expected instruction counts.

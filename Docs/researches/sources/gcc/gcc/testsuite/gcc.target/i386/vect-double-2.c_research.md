# Research: sources/gcc/gcc/testsuite/gcc.target/i386/vect-double-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/vect-double-2.c` is a vectorizer regression focused on GCC middle-end decisions for x86. The source presents a loop or data-movement pattern that should be vectorized in a specific way, and the test locks that down through tree-dump matchers rather than runtime execution.

## Important APIs/Data Structures
- Defined functions: `sse2_test`.
- Referenced external entry points: `abort`.
- File-scope state or operands under test: `N`.
- GCC attributes that shape semantics: `noinline`.

## Control Flow
The dominant control flow is a compact loop or straight-line vector expression chosen to expose one vectorizer decision point. GCC is expected to recognize the pattern, choose a profitable SIMD form, and then leave evidence in the vect dump that the requested transformation occurred.

## Dependencies
- Direct compile options: `"-O2 -ftree-vectorize -fno-tree-loop-distribute-patterns -mfpmath=sse -msse2 -mtune=atom -fdump-tree-vect-stats -mno-sse4"`.
- The test depends on GCC dump infrastructure because pass success is asserted through vect dump text, not only through emitted assembly.

## Integration Points
This file sits on the boundary between the tree vectorizer, loop unrolling or epilogue handling, target cost modeling, and x86 SIMD pattern recognition. The test will fail if any of those layers stop recognizing the source pattern or choose a different lowering that breaks the expected dump signature.

## Risks
- Dump-based expectations can break after legitimate vectorizer refactors, pass renaming, or wording changes even when the generated code is still correct.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -ftree-vectorize -fno-tree-loop-distribute-patterns -mfpmath=sse -msse2 -mtune=atom -fdump-tree-vect-stats -mno-sse4"`.
- `dg-final` and related checks: 1 parsed directives; 0 raw assembler scans; 0 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 1 counted tree-dump scans; 0 negative tree-dump scans; 0 expected diagnostics; 0 bogus-diagnostic guards.
- Representative matcher tokens: `Vectorized loops: 1`.

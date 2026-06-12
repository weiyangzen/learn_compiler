# Research: sources/gcc/gcc/testsuite/gcc.target/i386/l_fma_double_6.c

## Purpose
Disabling epilogues until we find a better way to deal with scans. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/l_fma_double_6.c` is an x86 GCC testsuite libm-fma case.

## Important APIs/Data Structures
- Preprocessor macros: `TYPE`.
- GCC attributes that shape semantics: `aligned(sizeof (double`.

## Control Flow
There is little explicit runtime sequencing in the source. The meaningful flow is the testsuite pipeline: preprocess, compile under target-specific options, and compare diagnostics or emitted assembly against directives.

## Dependencies
Included headers: `"l_fma_6.h"`. Direct compile options: `"-O3 -Wno-attributes -mfpmath=sse -mfma -mtune=generic -mno-fma4 -mno-avx512f"`. Additional compile options: `"--param vect-epilogues-nomask=0"`.

## Integration Points
The file integrates frontend math builtins, target-specific FMA enablement, and either libm runtime validation helpers or backend combine patterns that should preserve fused semantics. It also composes with local testsuite helpers such as `"l_fma_6.h"`. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Attribute-heavy cases depend on both frontend parsing and the backend honoring those attributes consistently.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O3 -Wno-attributes -mfpmath=sse -mfma -mtune=generic -mno-fma4 -mno-avx512f"`.
- `dg-additional-options`: `"--param vect-epilogues-nomask=0"`.
- `dg-final` checks: 8 parsed directives, including 0 raw scans, 8 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `vfmadd\[123\]+pd, vfmsub\[123\]+pd, vfnmadd\[123\]+pd, vfnmsub\[123\]+pd, vfmadd\[123\]+sd, vfmsub\[123\]+sd, and 2 more`.

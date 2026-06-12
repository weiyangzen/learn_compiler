# Research: sources/gcc/gcc/testsuite/gcc.target/i386/l_fma_float_2.c

## Purpose
Disabling epilogues until we find a better way to deal with scans. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/l_fma_float_2.c` is an x86 GCC testsuite libm-fma case.

## Important APIs/Data Structures
- Preprocessor macros: `TYPE`.

## Control Flow
There is little explicit runtime sequencing in the source. The meaningful flow is the testsuite pipeline: preprocess, compile under target-specific options, and compare diagnostics or emitted assembly against directives.

## Dependencies
Included headers: `"l_fma_2.h"`. Direct compile options: `"-O3 -Wno-attributes -mfpmath=sse -mfma -mtune=generic -mno-fma4 -mno-avx512f"`. Additional compile options: `"--param vect-epilogues-nomask=0"`.

## Integration Points
The file integrates frontend math builtins, target-specific FMA enablement, and either libm runtime validation helpers or backend combine patterns that should preserve fused semantics. It also composes with local testsuite helpers such as `"l_fma_2.h"`. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
The main risk is silent drift between source intent and backend behavior if expectations become narrower than the feature under test.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O3 -Wno-attributes -mfpmath=sse -mfma -mtune=generic -mno-fma4 -mno-avx512f"`.
- `dg-additional-options`: `"--param vect-epilogues-nomask=0"`.
- `dg-final` checks: 8 parsed directives, including 0 raw scans, 8 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `vfmadd\[123\]+ps, vfmsub\[123\]+ps, vfnmadd\[123\]+ps, vfnmsub\[123\]+ps, vfmadd\[123\]+ss, vfmsub\[123\]+ss, and 2 more`.

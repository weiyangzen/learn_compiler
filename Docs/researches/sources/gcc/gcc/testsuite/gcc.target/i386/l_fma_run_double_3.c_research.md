# Research: sources/gcc/gcc/testsuite/gcc.target/i386/l_fma_run_double_3.c

## Purpose
Test that the compiler properly optimizes floating point multiply and add instructions into FMA3 instructions. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/l_fma_run_double_3.c` is an x86 GCC testsuite libm-fma case.

## Important APIs/Data Structures
- Preprocessor macros: `TYPE`.

## Control Flow
The executable path enters `none` and drives a short scenario-specific harness. It also relies on included helper code. Most runtime checks reduce to straight-line comparisons followed by `abort`, `exit`, or silent success.

## Dependencies
Included headers: `"l_fma_3.h", "fma_run_double_results_3.h", "fma-check.h", "l_fma_main.h"`. Direct compile options: `"-O3 -Wno-attributes -mfpmath=sse -mfma"`. Effective-target prerequisites: `fma`.

## Integration Points
The file integrates frontend math builtins, target-specific FMA enablement, and either libm runtime validation helpers or backend combine patterns that should preserve fused semantics. It also composes with local testsuite helpers such as `"l_fma_3.h", "fma_run_double_results_3.h", "fma-check.h", "l_fma_main.h"`.

## Risks
The main risk is silent drift between source intent and backend behavior if expectations become narrower than the feature under test.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O3 -Wno-attributes -mfpmath=sse -mfma"`.
- `dg-require-effective-target`: `fma`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.

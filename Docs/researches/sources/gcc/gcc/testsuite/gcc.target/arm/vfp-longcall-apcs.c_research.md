# Research: sources/gcc/gcc/testsuite/gcc.target/arm/vfp-longcall-apcs.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It performs a runtime validation for vfp longcall apcs, using executable checks so code generation and helper semantics are both exercised instead of only matching assembly text.

## Important APIs/data structures
Locally defined entry points include `main`. External hooks referenced by name include `abort`. Named globals, arrays, or local data anchors include `a`, `i`, `l`.

## Control flow
Execution is centered on `main`with explicit failure exits or abort paths guarding the expected result and 1 conditional branch point(s) for result checking or alternate code paths.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Build-time tuning is supplied with `"-mapcs-frame -O -foptimize-sibling-calls -ffunction-sections"`. Skip logic is present via `"FDPIC does not support sibcall optimization" { arm*-*-uclinuxfdpiceabi`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. The runtime checks instead integrate with execution support by validating observable values rather than exact mnemonics.

## Risks
The main risk is semantic drift in generated code or helper routines: the file can still build, but runtime values may diverge because of lane selection, signedness, NaN handling, calling convention, or register preservation bugs. Exhaustive or table-driven loops in these tests are specifically guarding those corner cases.

## Test/build signals
`dg-do`: `run`. `dg-options`: `"-mapcs-frame -O -foptimize-sibling-calls -ffunction-sections"`. `dg-skip-if`: `"FDPIC does not support sibcall optimization" { arm*-*-uclinuxfdpiceabi`. Primary signal is successful compilation or assembly under the specified target and optimization options.

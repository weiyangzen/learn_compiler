# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/data-intrinsics.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/acle/data-intrinsics.c` checks ARM ACLE support for data intrinsics, mainly by compiling helper functions and validating that GCC emits the expected instructions or diagnostics.

## Important APIs/Data Structures
- Defined functions: `main`.
- Builtins or intrinsics under test: `__builtin_abort`.

## Control Flow
The test has an execution path rather than only a compile pass. It enters `main` and then runs straight-line helper logic before signaling success via normal return or failure via the local harness.

## Dependencies
Included headers: `"arm_acle.h"`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"arm_acle.h"`.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `run`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.

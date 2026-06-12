# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/data-intrinsics-armv6.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/acle/data-intrinsics-armv6.c` checks ARM ACLE support for data intrinsics armv6, mainly by compiling helper functions and validating that GCC emits the expected instructions or diagnostics.

## Important APIs/Data Structures
- Defined functions: `main`.
- Builtins or intrinsics under test: `__builtin_abort`.

## Control Flow
The test has an execution path rather than only a compile pass. It enters `main` and then runs straight-line helper logic before signaling success via normal return or failure via the local harness.

## Dependencies
Included headers: `"arm_acle.h"`. Option bundles injected by the testsuite: `arm_arch_v6t2`. Effective-target prerequisites: `arm_arch_v6t2_hw`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"arm_acle.h"`.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-add-options`: `arm_arch_v6t2`.
- `dg-require-effective-target`: `arm_arch_v6t2_hw`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.

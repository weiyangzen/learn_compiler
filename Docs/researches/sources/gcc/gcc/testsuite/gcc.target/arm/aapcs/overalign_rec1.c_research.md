# Research: sources/gcc/gcc/testsuite/gcc.target/arm/aapcs/overalign_rec1.c

## Purpose
Test AAPCS layout (alignment). In context, `sources/gcc/gcc/testsuite/gcc.target/arm/aapcs/overalign_rec1.c` is a target-specific aapcs test for the ARM GCC backend.

## Important APIs/Data Structures
- Defined functions: `__attribute__`.
- Preprocessor macros: `TESTFILE`.
- Named data structures or aliases: `a, struct __attribute__`.
- GCC attributes that materially affect behavior: `aligned(8`.

## Control Flow
The test has an execution path rather than only a compile pass. It enters `__attribute__` and then runs straight-line helper logic before signaling success via normal return or failure via the local harness.

## Dependencies
Included headers: `"abitest.h"`. Direct compile options: `"-O"`. Effective-target prerequisites: `arm32`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"abitest.h"`.

## Risks
Runtime and ABI-layout checks can fail for legitimate backend changes if register allocation, padding, or calling convention details move. Attribute-driven tests depend on frontend parsing and backend honoring the exact attribute semantics.

## Test/Build Signals
- `dg-do`: `run { target arm_eabi }`.
- `dg-options`: `"-O"`.
- `dg-require-effective-target`: `arm32`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.

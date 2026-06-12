# Research: sources/gcc/gcc/testsuite/gcc.target/arc/umulsihi3_z.c

## Purpose
Check if the optimizers are not removing the umulsihi3_imm instruction. In context, `sources/gcc/gcc/testsuite/gcc.target/arc/umulsihi3_z.c` is a target-specific runtime test for the ARC GCC backend.

## Important APIs/Data Structures
- Defined functions: `test, main`.
- Builtins or intrinsics under test: `__builtin_abort`.

## Control Flow
The test has an execution path rather than only a compile pass. It enters `main` and then runs straight-line helper logic before signaling success via normal return or failure via the local harness.

## Dependencies
Included headers: `<stdint.h>`. Direct compile options: `"-O2 -fno-inline"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling.

## Risks
Runtime and ABI-layout checks can fail for legitimate backend changes if register allocation, padding, or calling convention details move.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O2 -fno-inline"`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.

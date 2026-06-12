# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/ira2a.c

## Purpose
- Isolates `vec_dstst` with a pointer-to-byte-vector base and scalar control arguments in a standalone main program.
- The test likely exists to reproduce a narrow register-allocation or builtin-typing issue without the clutter of the larger intrinsic mixes.

## Important APIs and Data Structures
- Global `u8ptr` and `i` feed the `vec_dstst` call.
- The only VMX API in play is the data-stream touch intrinsic `vec_dstst`.

## Control Flow
- `main()` issues `vec_dstst(u8ptr, i, 3U)` and returns `0`.
- There is no branching or validation, keeping the source focused on the intrinsic invocation shape.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This integrates with overload resolution and lowering for VMX data-stream control intrinsics.
- It complements the commented-out `vec_dstst` reference in `ira2.c` by giving the form a dedicated source.

## Risks
- No semantic effect of the touch instruction is observed.
- The source only proves that the call form is accepted and can be emitted.

## Test and Build Signals
- Successful completion of `main()` is the only in-file signal.

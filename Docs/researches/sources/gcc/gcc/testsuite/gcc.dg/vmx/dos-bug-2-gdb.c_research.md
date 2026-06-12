# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/dos-bug-2-gdb.c

## Purpose
- Extends the prior GDB-oriented regression by returning a transformed vector instead of a raw global.
- The interest is in debugger visibility for a vector value produced by an intrinsic and returned by value.

## Important APIs and Data Structures
- Static global `v` is the source payload and `f()` returns `vec_splat(v, 0)`.
- The only VMX operation involved is the lane splat.

## Control Flow
- The program computes one splatted vector in `f()`, stores it in local `x` inside `main()`, and exits.
- This isolates a single transformed return value for debugger or ABI inspection.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- The file integrates with intrinsic lowering, vector return ABI rules, and debugger display of computed vector results.
- Compared with `dos-bug-1-gdb.c`, it adds just enough computation to expose bugs in register value tracking.

## Risks
- There is no runtime check on the splatted result.
- The source remains intentionally narrow and depends on external tooling to validate the interesting property.

## Test and Build Signals
- Silent exit is expected; the useful artifact is the debugger-visible local and return value.

# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/dos-bug-1-gdb.c

## Purpose
- Creates a minimal debugger-facing case where a function returns a whole `vector unsigned int` by value.
- The regression target is debug visibility and return-value handling for vector registers.

## Important APIs and Data Structures
- Static global `v` holds the sample vector payload.
- Helper `f()` returns that vector unchanged, and `main()` captures it in local `x`.

## Control Flow
- Control flow is minimal: call `f`, assign the result, return `0`.
- That simplicity makes the returned vector easy to inspect in a debugger without unrelated computation noise.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This file integrates with the vector return ABI and debugger register/value decoding.
- It pairs with `dos-bug-2-gdb.c`, which adds one intrinsic transformation before the return.

## Risks
- There is no explicit assertion on the returned value, so the source relies on external debug inspection to be useful.
- Only one vector type and one call shape are covered.

## Test and Build Signals
- A clean run just returns `0`; the important signal is inspectable vector return state.

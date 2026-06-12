# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/spill.c

## Purpose
This file stress-tests calling convention and register spilling for many VMX arguments passed through a variadic call. It ensures GCC can materialize many live vector locals and pass them correctly.

## Important APIs/data structures
- Helper constructors `u8()`, `s8()`, `b8()`, `u16()`, `s16()`, `b16()`, `u32()`, `s32()`, `b32()`, `f32()`, and `p16()` each return a zero-valued vector of a distinct type.
- `f()` holds 22 vector locals alive and forwards them to `g(vector unsigned char, ...)`.
- `g(...)` is an empty variadic sink; it exists to force argument passing.

## Control flow
- `main()` calls `f()`.
- `f()` initializes two groups of vector locals by calling the helper constructors.
- It makes one variadic call carrying all vector locals.
- There are no runtime checks; the signal is successful compilation and execution without ABI mishandling or crashes.

## Dependencies
- Requires `<altivec.h>` and target ABI support for variadic vector arguments.
- Depends on the compiler preserving distinct vector types across the call boundary.

## Integration points
- Exercises GCC's PowerPC register allocator, argument lowering, and spill/reload logic for VMX types in variadic contexts.
- The helper-return pattern also covers vector return-value handling before the call site.

## Risks
- Because `g()` ignores its arguments, some ABI mistakes may only surface as compile-time or low-level runtime issues, not semantic mismatches.
- It is intentionally a structural stress test rather than a value-checking test.

## Test/build signals
- Plain `main()` returns after calling `f()`.
- Success criterion is crash-free build and execution of the variadic vector call sequence.

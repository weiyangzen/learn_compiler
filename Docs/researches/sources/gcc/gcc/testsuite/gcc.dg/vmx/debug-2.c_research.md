# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/debug-2.c

## Purpose
- Defines initialized globals for the major VMX vector categories and passes their addresses to typed no-op functions, creating a stable set of named objects for debugger inspection.
- The goal is to ensure initialized vector globals and parameter types are emitted with usable debug metadata.

## Important APIs and Data Structures
- Important globals include `u8`, `s8`, `b8`, `u16`, `s16`, `b16`, `u32`, `s32`, `b32`, `f32`, and `p16`.
- There is one typed sink function per vector kind, all taking a pointer to the corresponding vector type.

## Control Flow
- `main()` calls each sink with the address of the matching initialized global.
- The sinks do nothing, so the only meaningful behavior is that the compiler must retain the types and initial values in debug-visible form.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This source integrates with vector-type debug info and with any companion tests that declare these globals as `extern`, such as `8-02.c`.
- It provides the concrete definitions for a broad set of vector objects that other compile or runtime tests can reference.

## Risks
- There is no semantic data validation; all value usefulness comes from debugger or linker-visible state.
- If this file is not linked with the intended companions, some external compile tests may only use it conceptually rather than directly.

## Test and Build Signals
- The program returns `0` unconditionally; the real signal is that the initialized objects and typed parameters exist for tooling and companion tests.

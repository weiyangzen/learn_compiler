# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/callabi/callabi.h

## Purpose
- Abstracts the native-versus-cross ABI selection logic for x86_64 SysV and Microsoft calling-convention tests, especially for variadic builtins and function attributes.

## Important APIs/Data Structures
- Important APIs are `CALLABI_CROSS`, `CALLABI_NATIVE`, `CROSS_VA_LIST`, and the `CROSS_VA_START` / `CROSS_VA_ARG` / `CROSS_VA_END` family, which map to SysV or MS builtins depending on `_WIN64`.

## Control Flow
- The header has no runtime of its own; it selects the opposite ABI attribute and matching variadic builtins at preprocessing time so each test body can write a single portable control-flow shape.

## Dependencies
- No additional file-local details were exposed beyond the direct source text.

## Integration Points
- This file integrates with DejaGnu as either a compile-only or run-time regression. In multi-file cases the `dg-additional-sources` directives define the link-time composition explicitly.

## Risks
- The header centralizes platform selection for cross-ABI attributes and variadic builtins. If `_WIN64` handling or builtin mapping changes, many callabi tests can fail in inconsistent ways.

## Test/Build Signals
- Build signal is successful compilation or execution under the GCC x86_64 ABI testsuite harness.

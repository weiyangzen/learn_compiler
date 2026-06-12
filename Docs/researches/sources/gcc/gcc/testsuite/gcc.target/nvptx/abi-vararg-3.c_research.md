# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/abi-vararg-3.c

## Purpose
64-bit var args should be aligned to 64 bits. The active entry points are `Baz`.

## Important APIs/Data Structures
Defined functions: `Baz`. Representative backend artifacts include `st.u64 [%stack+8],`.

## Control Flow
`Baz` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-additional-options "-Wno-pedantic -Wno-long-long" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for calling convention and varargs lowering. Success is judged through assembler-visible patterns such as `st.u64 [%stack+8],` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-Wno-pedantic -Wno-long-long" }. Final checks: `{ dg-final { scan-assembler "st.u64\t\\\[%stack\\+8\\\]," } }`.

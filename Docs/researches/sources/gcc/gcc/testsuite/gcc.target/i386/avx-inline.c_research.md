# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-inline.c

## Purpose
Check if avx target functions can inline lower target functions. In practice, `sources/gcc/gcc/testsuite/gcc.target/i386/avx-inline.c` is an i386 testsuite case centered on inline.

## Important APIs/Data Structures
Local entry points/helpers: __attribute__, main.

## Control Flow
Control flow is lightweight and stays inside helper functions such as __attribute__, main; the significant behavior is whether the file compiles successfully under the requested ISA options.

## Dependencies
Compiler options under test: "-O0 -mno-avx -mno-sse3". Attributes affecting code generation: always_inline,target("sse3", target("avx".

## Integration Points
It plugs into the GCC DejaGnu harness through a conventional test entry point that either runs directly or is wrapped by target-gating helper code.

## Risks
The test is optimization-sensitive because it intentionally compiles at `-O0`, which exercises a different intrinsic expansion path than most optimized codegen tests.

## Test/Build Signals
`dg-do` modes: compile. `dg-options`: "-O0 -mno-avx -mno-sse3". No explicit assembler matcher is present; success is driven by compile/run completion and any in-test `abort`/printf logic.

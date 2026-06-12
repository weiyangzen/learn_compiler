# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-vnni-4.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-vnni-4.c` is a compile-focused AVX/i386 testsuite case for vnni 4; it mainly validates that GCC accepts the source under the specified ISA flags and emits or avoids specific instructions.

## Important APIs/Data Structures
Local entry points/helpers: __attribute__.

## Control Flow
Control flow is lightweight and stays inside helper functions such as __attribute__; the significant behavior is whether the file compiles successfully under the requested ISA options.

## Dependencies
Compiler options under test: "-O2 -march=x86-64". Attributes affecting code generation: __gnu_inline__, __always_inline__, target("avx512vnni,avx512vl", target("avxvnni".

## Integration Points
Its observable integration with the backend is the emitted assembler stream, which the dg-final regexes treat as the contract between front-end intrinsics and x86 pattern selection.

## Risks
The main risk is backend drift: intrinsic lowering, immediate handling, or instruction selection may change while the test still assumes one narrow encoding pattern.

## Test/Build Signals
`dg-do` modes: compile. `dg-options`: "-O2 -march=x86-64". Post-build checks: dg-error=1.

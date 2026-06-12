# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-3.c` is a compile-focused AVX/i386 testsuite case for 3; it mainly validates that GCC accepts the source under the specified ISA flags and emits or avoids specific instructions.

## Important APIs/Data Structures
Local entry points/helpers: foo128. Key vector/scalar types: _Decimal128.

## Control Flow
Control flow is lightweight and stays inside helper functions such as foo128; the significant behavior is whether the file compiles successfully under the requested ISA options.

## Dependencies
Compiler options under test: "-O2 -mavx -std=gnu99". Effective-target gates: dfp.

## Integration Points
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-3.c` integrates primarily through DejaGnu directives rather than cross-file call graphs.

## Risks
The main risk is backend drift: intrinsic lowering, immediate handling, or instruction selection may change while the test still assumes one narrow encoding pattern.

## Test/Build Signals
`dg-do` modes: compile. `dg-require-effective-target` gates: dfp. `dg-options`: "-O2 -mavx -std=gnu99". No explicit assembler matcher is present; success is driven by compile/run completion and any in-test `abort`/printf logic.

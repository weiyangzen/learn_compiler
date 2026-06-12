# Research: sources/gcc/gcc/testsuite/gcc.target/i386/hle-cmpxchg-rel-1.c

## Purpose
This compile-only Hardware Lock Elision test feeds one atomic primitive through the x86 `-mhle` lowering path and then checks that the emitted instruction carries the expected acquire or release prefix.

## Important APIs/data structures
Locally defined routines: `hle_cmpxchg`. Atomic entry points under test: `__atomic_compare_exchange_n`.

## Control flow
The file keeps runtime control flow nearly trivial on purpose. GCC is expected to compile one focused construct, and DejaGnu then inspects emitted assembly, diagnostics, or dump files to decide whether the optimization or backend rule fired.

## Dependencies
Externally provided symbols or callbacks: `__atomic_compare_exchange_n`. Compiler-provided operations under test: `__atomic_compare_exchange_n`.

## Integration points
The primary integration point is DejaGnu: directives select the target, compiler flags, and final pattern checks that connect this source file to GCC’s regression suite. The backend-facing contract is visible in the final scan clauses, which look for `lock;?\[ \n\t\]+\(xrelease\|\.byte\[ \t\]+0xf3\)\[ \t\n\]+cmpxchg`. Compiler-option integration is explicit through `-march=x86-64 -mhle`.

## Risks
The test is tightly coupled to exact backend code shape. Small instruction-selection, register-allocation, assembler-syntax, or target-default changes can break the regex-based expectations even when user-visible semantics remain correct.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-march=x86-64 -mhle`. Final checks: `/* { dg-final { scan-assembler "lock;?\[ \n\t\]+\(xrelease\|\.byte\[ \t\]+0xf3\)\[ \t\n\]+cmpxchg" } } */`.

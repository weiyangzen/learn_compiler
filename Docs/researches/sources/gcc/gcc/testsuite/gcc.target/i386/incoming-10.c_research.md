# Research: sources/gcc/gcc/testsuite/gcc.target/i386/incoming-10.c

## Purpose
This compile-only regression test checks when x86 stack realignment or incoming-boundary repair should be emitted for the function shape in `incoming-10.c`. The selected options `-w -mstackrealign -fomit-frame-pointer -O3 -march=barcelona -mpreferred-stack-boundary=4` drive whether GCC must realign `%esp` before handling vectors, varargs, or aligned locals.

## Important APIs/data structures
Locally defined routines: `f`. Named structs, unions, or enums: `s`.

## Control flow
The control flow is intentionally simple: each file declares one function shape that forces or avoids stack adjustment, then relies on the final assembler scan to verify whether GCC inserted an incoming-boundary realignment sequence.

## Dependencies
Externally provided symbols or callbacks: `g`.

## Integration points
The primary integration point is DejaGnu: directives select the target, compiler flags, and final pattern checks that connect this source file to GCC’s regression suite. The backend-facing contract is visible in the final scan clauses, which look for `andl\[\\t \]*\\$-16,\[\\t \]*%esp`. Compiler-option integration is explicit through `-w -mstackrealign -fomit-frame-pointer -O3 -march=barcelona -mpreferred-stack-boundary=4`.

## Risks
The test is tightly coupled to exact backend code shape. Small instruction-selection, register-allocation, assembler-syntax, or target-default changes can break the regex-based expectations even when user-visible semantics remain correct.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-w -mstackrealign -fomit-frame-pointer -O3 -march=barcelona -mpreferred-stack-boundary=4`. Final checks: `/* { dg-final { scan-assembler "andl\[\\t \]*\\$-16,\[\\t \]*%esp" } } */`.

# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fuse-caller-save-rec.c

## Purpose
This test targets IPA register-allocation behavior (`-fipa-ra`) on x86 under `-O2 -fipa-ra -fomit-frame-pointer -fno-optimize-sibling-calls, -mregparm=1`. It checks whether caller-save traffic can be avoided while still preserving the dataflow needed by helpers such as `bar, foo`.

## Important APIs/data structures
Locally defined routines: `bar, foo`. Attributes that steer backend behavior: `noinline`.

## Control flow
The file defines `bar, foo` as a minimal control-flow skeleton. Those routines exist only to make a backend choice visible enough for the DejaGnu scans.

## Dependencies
The file has no meaningful library dependency beyond the compiler, the DejaGnu harness, and the x86 backend options encoded in its directives.

## Integration points
The primary integration point is DejaGnu: directives select the target, compiler flags, and final pattern checks that connect this source file to GCC’s regression suite. The backend-facing contract is visible in the final scan clauses, which look for `push, pop, addl\t%\[re\]?dx, %\[re\]?ax, call\t_?bar`. Compiler-option integration is explicit through `-O2 -fipa-ra -fomit-frame-pointer -fno-optimize-sibling-calls, -mregparm=1`.

## Risks
Because the file is intentionally minimal, most maintenance risk sits in hidden assumptions: target feature availability, GCC-specific builtins or attributes, and DejaGnu scan patterns that can become stale as the backend evolves.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-O2 -fipa-ra -fomit-frame-pointer -fno-optimize-sibling-calls, -mregparm=1`. Final checks: `/* { dg-final { scan-assembler-not "push" } } */, /* { dg-final { scan-assembler-not "pop" } } */, /* { dg-final { scan-assembler-times "addl\t%\[re\]?dx, %\[re\]?ax" 1 } } */, /* { dg-final { scan-assembler-times "call\t_?bar" 2 } } */`.

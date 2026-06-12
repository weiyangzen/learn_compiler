# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-shr-reg.c

## Purpose
- variable shift-right vector lowering coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Functions or generated entry points under test: f, g.
- Assembler patterns/oracles: neg\\tv; ushl\\tv; sshl\\tv.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: f, g.
- The source contains 2 explicit loop(s), which are the vectorizer or runtime-check focal point.

## Dependencies
- Direct includes: stdint.h, stdio.h.
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O3 -march=armv8.2-a".
- Within the provided subset, this file is reused by: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-shr-reg-run.c.
- Target feature gating is explicit via `#pragma GCC target`: +nosve.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.
- Feature gating assumes a non-SVE code path; target-default changes could invalidate the intended backend path.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O3 -march=armv8.2-a".
- Assembler/body expectations: `neg\\tv`; `ushl\\tv`; `sshl\\tv`.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.

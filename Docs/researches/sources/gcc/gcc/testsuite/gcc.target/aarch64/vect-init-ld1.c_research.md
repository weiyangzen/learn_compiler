# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-init-ld1.c

## Purpose
- vector initializer lowering and load/dup formation coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Functions or generated entry points under test: FUNC8.
- Key intrinsics/builtins referenced directly: vector_size.
- Assembler patterns/oracles: ld1r\t; dup\t; ins\t.
- Local macros shape the test surface: FUNC2, FUNC4, FUNC8.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: FUNC8.

## Dependencies
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O2".

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O2".
- Assembler/body expectations: `ld1r\t`; `dup\t`; `ins\t`.
- Negative codegen checks: `ld1r\t` must not appear; `dup\t` must not appear; `ins\t` must not appear.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.

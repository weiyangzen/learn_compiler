# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect_int32x2x4_1.c

## Purpose
- intrinsic-specific vector operation coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Functions or generated entry points under test: test_1.
- Assembler patterns/oracles: \t(add|sub).*sp; \t(ld|st)\[rp\].

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: test_1.
- The source contains 1 explicit loop(s), which are the vectorizer or runtime-check focal point.

## Dependencies
- Direct includes: arm_neon.h.
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O3 -fdump-rtl-expand".
- The test depends on GCC exposing the expected AArch64 NEON builtin types and intrinsic declarations from `arm_neon.h`.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O3 -fdump-rtl-expand".
- Assembler/body expectations: `\t(add|sub).*sp`; `\t(ld|st)\[rp\]`.
- Negative codegen checks: `\t(add|sub).*sp` must not appear; `\t(ld|st)\[rp\]` must not appear.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.

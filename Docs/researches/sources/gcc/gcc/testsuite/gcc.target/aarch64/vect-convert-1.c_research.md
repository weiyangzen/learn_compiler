# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-convert-1.c

## Purpose
- vector type conversion lowering coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The test also inspects final assembly for specific AArch64 mnemonics. Vectorizer dump patterns are part of the pass/fail criteria.

## Important APIs/Data Structures
- Functions or generated entry points under test: f.
- Key intrinsics/builtins referenced directly: vector_size, __builtin_convertvector.
- Assembler patterns/oracles: \txtn\t; \tuxtl\t; \txtn\t (expected 1x); \tuxtl\t (expected 1x).

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: f.

## Dependencies
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O2 -fdump-tree-veclower2".

## Integration Points
- The test integrates with the vectorizer dump pipeline, not just the assembler printer, so both pass structure and final code matter.
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.
- Tree-dump expectations can become brittle when vectorizer diagnostics or loop-discovery wording changes.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O2 -fdump-tree-veclower2".
- Counted assembler expectations: `\txtn\t` x1; `\tuxtl\t` x1.
- Assembler/body expectations: `\txtn\t`; `\tuxtl\t`.
- Vectorizer dump signals: ` = .v4hi. a_` x1; ` = .v4si. ` x1.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.

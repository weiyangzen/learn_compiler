# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/unpacked_cond_fnmls_1.c

## Purpose
- This testcase focuses on predicated operations over unpacked vectors, checking how GCC combines loads, predicate materialization, merge semantics, and the target SVE arithmetic instruction.
- Within the GCC AArch64 SVE testsuite, it is primarily a regression guard for vectorizer, instruction-selection, predicate-generation, or ABI-preservation behavior rather than for general application logic.

## Important APIs/Data Structures
- Macro-generated coverage is driven by `FMLA`, `FMLS`, `FNMLA`, `FNMLS`, `a_i`, `b_i`, `c_i`, `TEST_FN`, `TEST_ALL`, which expands the same source idea across multiple data widths, types, or operand variants.
- Compiler builtins referenced explicitly: `__builtin_fma`.

## Control Flow
- The core control flow is loop-centric: the file presents one or more small kernels whose body shape is chosen to trigger a specific vectorizer or instruction-selection path.
- The observable pass/fail flow is “compile or assemble, then scan the resulting assembly for exact mnemonics, counts, or forbidden fallbacks”.

## Dependencies
- Compilation options encoded in the testcase: `-O2 -ftree-vectorize -moverride=sve_width=2048 -fno-trapping-math`.
- Header/source dependencies visible in the file: `stdint.h`.
- DejaGNU mode selection comes from `{ dg-do compile }`, which determines whether the test is compile-only, assemble-only, or runtime hardware-gated.

## Integration Points
- The integration point is the vectorizer/backend lowering for widened lanes, especially the handoff between unpack formation, predicate management, and the final arithmetic or conversion opcode.

## Risks
- The test is tightly coupled to current code-generation spelling, so benign instruction scheduling or mnemonic reshaping can fail the test even if semantics remain correct.

## Test/Build Signals
- Assembler-level pass criteria are encoded through 10 `scan-assembler*` directives, checking for exact SVE mnemonics, forbidden fallback sequences, or expected instruction counts.

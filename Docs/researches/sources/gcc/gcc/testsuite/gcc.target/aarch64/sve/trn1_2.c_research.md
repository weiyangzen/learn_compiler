# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/trn1_2.c

## Purpose
- This testcase uses explicit `__builtin_shuffle` masks to prove the backend recognizes the pattern as a `trn1` transpose across the requested lane width and operand shape.
- Within the GCC AArch64 SVE testsuite, it is primarily a regression guard for vectorizer, instruction-selection, predicate-generation, or ABI-preservation behavior rather than for general application logic.

## Important APIs/Data Structures
- Primary functions/macros generated in this file include `qi_trn1_h_a`, `qi_trn1_h_b`, `qi_trn1_h_c`, `qi_trn1_h_two_op`, `qi_trn1_s`, `qi_trn1_s_two_op`, `qi_trn1_d`, `qi_trn1_d_two_op`.
- Macro-generated coverage is driven by `PERM0`, `PERM1`, `PERM2`, `PERM3`, `PERM4`, `PERM5`, `PERM6`, which expands the same source idea across multiple data widths, types, or operand variants.
- Compiler builtins referenced explicitly: `__builtin_shuffle`.

## Control Flow
- Validation is driven by `check-function-bodies`, so the functional body shape matters as much as final instruction mnemonics; the expected regex appears inline above each function.

## Dependencies
- Compilation options encoded in the testcase: `-O -msve-vector-bits=2048 -mlittle-endian --save-temps`.
- DejaGNU mode selection comes from `{ dg-do assemble { target aarch64_asm_sve_ok } }`, which determines whether the test is compile-only, assemble-only, or runtime hardware-gated.

## Integration Points
- The expected regex bodies tie the source directly to the backend pattern recognizers that should produce the named instruction sequence.

## Risks
- The test is tightly coupled to current code-generation spelling, so benign instruction scheduling or mnemonic reshaping can fail the test even if semantics remain correct.
- Assemble-only coverage proves instruction selection but does not directly check runtime correctness, so semantic regressions could pass if they still produce the expected mnemonic pattern.

## Test/Build Signals
- Backend regex validation is encoded through 1 `check-function-bodies` directives that match whole function bodies rather than isolated mnemonics.

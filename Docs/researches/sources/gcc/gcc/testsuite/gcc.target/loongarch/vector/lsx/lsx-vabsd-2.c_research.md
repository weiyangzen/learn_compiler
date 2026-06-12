# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vabsd-2.c

## Purpose
This file is the unsigned companion to `lsx-vabsd-1.c`, validating LSX absolute-difference intrinsics for unsigned byte, halfword, word, and doubleword lanes.

## Important APIs/data structures
It uses the same runtime test structure: `__m128i` temporaries initialized through `unsigned long *` alias stores, plus `ASSERTEQ_64` checks from the shared harness. The key intrinsics are `__lsx_vabsd_bu`, `__lsx_vabsd_hu`, `__lsx_vabsd_wu`, and `__lsx_vabsd_du`.

## Control flow
`main` executes a straight-line series of test vectors. Each block writes operands, writes the expected result, runs one unsigned `vabsd` intrinsic, and compares actual to expected. The cases cover zeros, equal operands, mixed nonzero patterns, and values that expose unsigned subtraction-distance behavior.

## Dependencies
Dependencies match the signed variant: LSX intrinsic declarations, runtime execution on LSX-capable code, correctness macros, and relaxed aliasing assumptions from `-fno-strict-aliasing`.

## Integration points
This test complements the signed version by checking the backend's selection and semantics for the unsigned opcode forms. Together the pair gives coverage over the eight `vabsd` instruction families that also appear in the large builtin smoke test.

## Risks
The test is data-heavy and not self-describing, so future maintainers must reason from hexadecimal patterns. It also validates only sampled operand combinations rather than exhaustively exploring unsigned wraparound space.

## Test/build signals
Pass criteria are successful execution and zero assertion failures across all unsigned `vabsd` cases. A failure would indicate incorrect unsigned lane handling in intrinsic expansion or generated code.

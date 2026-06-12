# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-broadcast-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-broadcast-1.c` verifies that scalar `_Float16` values are injected into vector registers with AVX512-FP16 move/broadcast instructions rather than through slower conversion sequences.

## Important APIs/data structures
Vector and mask types referenced: _Float16. Preprocessor knobs shaping the test: CONSTANT, FOO.

## Control flow
Control flow is deliberately minimal: a wrapper function performs one or more intrinsic/builtin calls and stores the result. The real pass/fail decision happens after compilation through dg-final assembler pattern checks such as \[^\n\]*\\\{1to8\\\}, \[^\n\]*\\\{1to16\\\}, \[^\n\]*\\\{1to32\\\}, \[^\n\]*\\\{1to8\\\}, and 2 more.

## Dependencies
Required compiler options: -O2 -mavx512fp16 -mavx512vl -mavx512dq. Local preprocessor definitions: CONSTANT, FOO.

## Integration points
The final integration step is with DejaGnu dg-final scanning, which inspects the produced assembler for exact mnemonics, masking decorators, or forbidden fallback sequences.

## Risks
Assembler-regex tests are brittle: harmless mnemonic spelling changes, register-allocation differences, or alternative but equivalent instruction sequences can trigger failures.

## Test/build signals
Execution mode: /* { dg-do compile } */. Build flags: -O2 -mavx512fp16 -mavx512vl -mavx512dq. Assembler checks present: 6.

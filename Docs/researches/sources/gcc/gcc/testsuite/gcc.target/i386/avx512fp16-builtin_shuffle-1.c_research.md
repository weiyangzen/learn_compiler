# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-builtin_shuffle-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-builtin_shuffle-1.c` is a compile-only AVX512-FP16 intrinsic/codegen test that wraps one or more half-precision APIs and uses assembler scans to pin down the exact instruction form GCC should emit.

## Important APIs/data structures
Intrinsics/builtins under test: __builtin_shuffle. Vector and mask types referenced: _Float16. Preprocessor knobs shaping the test: PERM_CONST_RANDOM_v32hi, PERM_CONST_RANDOM_RANGE32_v32hi, PERM_CONST_RANDOM_v16hi, PERM_CONST_RANDOM_RANGE16_v16hi, PERM_CONST_RANDOM_v8hi, PERM_CONST_RANDOM_RANGE8_v8hi, PERM_CONST_RANDOM, PERM_CONST_RANDOM_RANGE, SHUFFLE_CONST_RANDOM, SHUFFLE_VEC_INDEX.

## Control flow
Control flow is deliberately minimal: a wrapper function performs one or more intrinsic/builtin calls and stores the result. The real pass/fail decision happens after compilation through dg-final assembler pattern checks such as movw, vpermi2w, vpermw, vpshufb, and 6 more.

## Dependencies
Required compiler options: -mavx512fp16 -mavx512vl -O2. Local preprocessor definitions: PERM_CONST_RANDOM_v32hi, PERM_CONST_RANDOM_RANGE32_v32hi, PERM_CONST_RANDOM_v16hi, PERM_CONST_RANDOM_RANGE16_v16hi, PERM_CONST_RANDOM_v8hi, PERM_CONST_RANDOM_RANGE8_v8hi, PERM_CONST_RANDOM, PERM_CONST_RANDOM_RANGE, SHUFFLE_CONST_RANDOM, SHUFFLE_VEC_INDEX.

## Integration points
It exercises backend builtin expansion for __builtin_shuffle. The final integration step is with DejaGnu dg-final scanning, which inspects the produced assembler for exact mnemonics, masking decorators, or forbidden fallback sequences.

## Risks
Assembler-regex tests are brittle: harmless mnemonic spelling changes, register-allocation differences, or alternative but equivalent instruction sequences can trigger failures.

## Test/build signals
Execution mode: /* { dg-do compile } */. Build flags: -mavx512fp16 -mavx512vl -O2. Assembler checks present: 10.

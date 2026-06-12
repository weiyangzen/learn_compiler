# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-vcond-2.c

## Purpose
This file checks vectorized conditional selection for floating-point comparisons, including ordered, unordered, and negated relation families. It ensures GCC maps builtin floating comparison predicates to LASX floating compare instructions.

## Important APIs/Data Structures
- `<stdint-gcc.h>` for integer result types.
- Predicate macros such as `eq`, `ordered`, `unordered`, `ult`, `uge`, and `nugt`.
- `TEST_LOOP` generates loops that choose between `src[i]` and a fallback scalar based on `CMP(aval, bval)`.
- `TEST_CMP` instantiates the loops for `int32_t`, `uint32_t`, `float`, `int64_t`, `uint64_t`, and `double`.

## Control Flow
Each generated loop:
1. Reads floating comparison operands.
2. Evaluates one predicate, often through builtins like `__builtin_isunordered`.
3. Selects either `srcval` or `fallback`.
4. Stores the result.
The vectorizer should turn those predicates into LASX `xvfcmp.*` instructions.

## Dependencies
- `-O2 -ftree-vectorize -fno-vect-cost-model -fno-unroll-loops -mlasx`.
- GCC floating comparison builtins and vectorizer.
- LoongArch LASX floating compare instruction patterns.

## Integration Points
- Tests the mapping from front-end floating relational builtins to backend compare predicates.
- Mixes integer and floating result arrays so the compare mask plumbing is exercised in multiple contexts.

## Risks
- The file checks compare mnemonic counts, not the final blend/select instructions.
- Ordered/unordered predicate lowering can be sensitive to internal canonicalization changes.

## Test/Build Signals
- Fixed assembler counts are required for `xvfcmp.ceq`, `cune`, `slt`, `sle`, `cor`, `cun`, `cueq`, `cule`, and `cult` in both `.s` and `.d` forms.
- Compile-only and vectorization-driven.

# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vcond-2.c

## Purpose
This compile-only test targets floating-point conditional selection and ordered/unordered compare handling under vectorization. It ensures loops using C relational operators and `__builtin_is*` predicates lower to the expected LSX floating compare instructions.

## Important APIs/Data Structures
- Macro predicates such as `eq`, `ne`, `olt`, `ordered`, `unordered`, `ueq`, `ult`, `nule`, and related forms encode IEEE ordered/unordered comparison semantics.
- `TEST_LOOP` generates loop bodies that assign `dest[i] = CMP(aval, bval) ? srcval : fallback`.
- `TEST_CMP` expands each comparison across `int32_t`, `uint32_t`, `float`, `int64_t`, `uint64_t`, and `double` result/destination pairings.

## Control Flow
- Each generated function is a single vectorizable loop with per-element loads, a floating-point comparison, and a select between `src[i]` and a scalar fallback.
- The file never runs; instead it relies on backend-visible compare instruction counts.
- `dg-final` directives require specific `vfcmp` forms such as `ceq`, `cune`, `slt`, `sle`, `cor`, `cun`, `cueq`, `cule`, and `cult` in exact frequencies for `.s` and `.d` element modes.

## Dependencies
- Includes `stdint-gcc.h`.
- Uses GCC builtins like `__builtin_isunordered`, `__builtin_isless`, `__builtin_islessequal`, and related predicates.
- Built under `-O2 -ftree-vectorize -fno-vect-cost-model -fno-unroll-loops -mlsx`.

## Integration Points
- Bridges GCC's front-end builtin floating comparison semantics, vectorizer recognition, and LoongArch LSX floating compare selection.
- Especially valuable for preserving correct ordered/unordered lowering, which is easy to regress when compare predicates are remapped.

## Risks
- Ordered/unordered predicate lowering is semantically subtle, so exact compare opcode expectations can drift if the backend introduces equivalent alternative encodings.
- Macro density makes direct function-by-function debugging harder when one scan count changes.
- Like other compile-only tests, it cannot catch runtime issues unrelated to emitted mnemonic choice.

## Test/Build Signals
- `dg-do compile` and the long `scan-assembler-times` list are the primary signals.
- Passing requires both successful vectorization and backend emission of the expected `vfcmp.*` mnemonics with the exact requested counts.
- The optimization flags make the file sensitive to vectorizer profitability and compare canonicalization changes.

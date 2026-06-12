# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-vcond-1.c

## Purpose
This file validates vectorized conditional-selection code generation for integer comparisons on LASX. It expands many loop kernels and checks that signed/unsigned relational operators map to the expected comparison instructions.

## Important APIs/Data Structures
- `<stdint-gcc.h>` provides fixed-width integer types.
- `DEF_VCOND_VAR` macro generates functions of the form `r[i] = aval COND bval ? xval : yval`.
- Macro families expand over signed, unsigned, float-result, and double-result cases for `>`, `<`, `>=`, `<=`, `==`, and `!=`.

## Control Flow
Each generated function:
1. Loads one destination element pair `xval`/`yval`.
2. Loads comparison operands `aval` and `bval`.
3. Evaluates a scalar conditional expression.
4. Stores either `xval` or `yval`.
The vectorizer is expected to convert these loops into LASX compare-and-select sequences.

## Dependencies
- `-O2 -ftree-vectorize -fno-unroll-loops -fno-vect-cost-model -mlasx`.
- GCC vectorizer and LoongArch compare lowering.

## Integration Points
- Bridges generic loop vectorization with LASX compare opcodes such as `xvslt`, `xvsle`, and `xvseq`.
- Covers mixed cases where compare element type differs from result element type.

## Risks
- The test measures compare instruction counts, not the full select sequence.
- Macro expansion creates many functions, so a small backend counting change can shift several expectations at once.

## Test/Build Signals
- `dg-final` expects fixed counts for `xvslt.*`, `xvsle.*`, and `xvseq.*` across byte, halfword, word, and doubleword lanes.
- Compile-only; no runtime validation of selected values.

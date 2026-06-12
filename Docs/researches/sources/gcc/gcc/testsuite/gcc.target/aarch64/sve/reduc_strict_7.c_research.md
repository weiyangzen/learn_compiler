# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/reduc_strict_7.c

## Purpose
- This file is a GCC `compile-only code-generation test` under `gcc.target/aarch64/sve`, spanning 21 source line(s). It primarily targets reduction recognition and SVE horizontal lowering.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Named functions: `double_reduc`.
- Core scalar/vector types mentioned: `float`, `int`, `double`.
- Pragmas affecting compilation: `GCC unroll 0`.

## Control Flow
- Visible entry points: double_reduc.
- Syntactic control-flow markers in the source: 2 `for` loop(s), 1 explicit return(s).
- Key helper/intrinsic calls appearing in expressions include float.

## Dependencies
- Relies on GCC vectorizer passes being enabled, so the expected behavior is coupled to tree-vect analysis and AArch64 cost modelling.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.
- Also serves as a vectorizer integration point, because scalar source patterns are expected to become scalable SVE loops or reductions.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Primary options: `-O2 -ftree-vectorize -fdump-tree-vect-details`.
- Post-build checks present: `/* { dg-final { scan-assembler-times {\tfadda\ts[0-9]+, p[0-7], s[0-9]+, z[0-9]+\.s\n} 1 } } */`; `/* { dg-final { scan-tree-dump "Detected double reduction" "vect" } } */`; `/* { dg-final { scan-tree-dump-not "OUTER LOOP VECTORIZED" "vect" } } */`.

# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/rev_2.c

## Purpose
- This file is a GCC `assemble-only code-generation test` under `gcc.target/aarch64/sve`, spanning 177 source line(s). It primarily targets instruction selection for element rearrangement or scalar/vector idioms; builtin-to-vectorizer lowering.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Macro layer: `PERM0`, `PERM1`, `PERM2`, `PERM3`, `PERM4`, `PERM5`, `PERM6`.
- Named functions: `qi_rev_h`, `qi_rev_s`, `qi_rev_d`, `hi_rev_s`, `hf_rev_s`, `bf_rev_s`, `hi_rev_d`, `hf_rev_d`, `bf_rev_d`, `si_rev_d`, `sf_rev_d`.
- Core scalar/vector types mentioned: `_Float16`, `int`, `float`.
- Compiler builtins under test: `__builtin_shuffle`.

## Control Flow
- Visible entry points: qi_rev_h, qi_rev_s, qi_rev_d, hi_rev_s, hf_rev_s, bf_rev_s, hi_rev_d, hf_rev_d, bf_rev_d, si_rev_d ....
- Syntactic control-flow markers in the source: 11 explicit return(s).
- Key helper/intrinsic calls appearing in expressions include __attribute__, vector_size, ptrue, ld1b, rev, __builtin_shuffle, ld1h, ld1w.

## Dependencies
- The main external dependency is the GCC testsuite harness plus the specific AArch64/SVE backend mode implied by this assemble-only code-generation test.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.

## Test/Build Signals
- DejaGnu mode: `assemble`.
- Primary options: `-O -msve-vector-bits=2048 -mlittle-endian --save-temps`.
- Post-build checks present: `/* { dg-final { check-function-bodies "**" "" } } */`.

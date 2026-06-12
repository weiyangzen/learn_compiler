# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pred-not-gen-4.c

## Purpose
- This file is a GCC `compile-only code-generation test` under `gcc.target/aarch64/sve`, spanning 13 source line(s). It primarily targets predicate materialization and predicate-logic code generation; builtin-to-vectorizer lowering.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Named functions: `f13`.
- Core scalar/vector types mentioned: `double`, `int`.
- Compiler builtins under test: `__builtin_isunordered`.

## Control Flow
- Visible entry points: f13.
- Syntactic control-flow markers in the source: 1 `for` loop(s).
- Key helper/intrinsic calls appearing in expressions include __builtin_isunordered.

## Dependencies
- The main external dependency is the GCC testsuite harness plus the specific AArch64/SVE backend mode implied by this compile-only code-generation test.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Primary options: `-O3`.
- Post-build checks present: `/* { dg-final { scan-assembler-not {\tbic\t} } } */`; `/* { dg-final { scan-assembler-times {\tnot\tp[0-9]+\.b, p[0-9]+/z, p[0-9]+\.b\n} 1 } } */`; `/* { dg-final { scan-assembler-times {\tfcmuo\tp[0-9]+\.d, p[0-9]+/z, z[0-9]+\.d, z[0-9]+\.d} 1 } } */`.

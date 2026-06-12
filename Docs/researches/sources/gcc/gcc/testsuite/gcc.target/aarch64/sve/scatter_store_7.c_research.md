# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/scatter_store_7.c

## Purpose
- This file is a GCC `assemble-only code-generation test` under `gcc.target/aarch64/sve`, spanning 15 source line(s). It primarily targets memory access lowering for masked/gather/scatter SVE operations.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Headers: `scatter_store_6.c`.
- Macro layer: `INDEX16`, `INDEX32`.
- Core scalar/vector types mentioned: `uint16_t`, `uint32_t`.

## Control Flow
- Behavior is emitted primarily through macro templates such as INDEX16, INDEX32, so most concrete test functions are generated at preprocessing time.

## Dependencies
- Pulls in local test fragments or support files: `scatter_store_6.c`.
- Relies on GCC vectorizer passes being enabled, so the expected behavior is coupled to tree-vect analysis and AArch64 cost modelling.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.
- Also serves as a vectorizer integration point, because scalar source patterns are expected to become scalable SVE loops or reductions.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.
- Macro-generated coverage compresses many cases into one file, but it can make failures harder to localize to a single type or operation variant.

## Test/Build Signals
- DejaGnu mode: `assemble`.
- Primary options: `-O2 -ftree-vectorize --save-temps --param aarch64-vect-compare-costs=0`.
- Post-build checks present: `/* { dg-final { scan-assembler-times {\tuunpkhi\tz[0-9]+\.s, z[0-9]+\.h\n} 3 } } */`; `/* { dg-final { scan-assembler-times {\tuunpklo\tz[0-9]+\.s, z[0-9]+\.h\n} 3 } } */`; `/* { dg-final { scan-assembler-times {\tuunpkhi\tz[0-9]+\.d, z[0-9]+\.s\n} 3 } } */`; `/* { dg-final { scan-assembler-times {\tuunpklo\tz[0-9]+\.d, z[0-9]+\.s\n} 3 } } */` ...

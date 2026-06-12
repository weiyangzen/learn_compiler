# Research: sources/gcc/gcc/testsuite/gcc.target/i386/tbm-bextri-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/tbm-bextri-1.c` is an x86 intrinsic-to-instruction mapping test. It calls target-specific builtins or intrinsics and then uses assembler scans to prove GCC lowers them to the expected machine instructions under the requested feature flags.

## Important APIs/Data Structures
- Defined functions: `main`.
- Referenced external entry points: `link_error`.
- File-scope state or operands under test: `a, b`.

## Control Flow
Each helper is usually a one-intrinsic wrapper. That keeps the generated RTL and final assembler easy to attribute to a specific builtin expansion, immediate encoding, or register constraint, with minimal unrelated optimization noise.

## Dependencies
- Direct compile options: `"-O2 -mtbm -fdump-tree-optimized"`.
- Headers used to expose target APIs or harness helpers: `x86intrin.h`.

## Integration Points
The critical integration point is the handoff from target headers and builtins into x86 builtin expansion and final instruction selection. `dg-final` assembler scans make the machine mnemonic, operand form, and sometimes immediate encoding part of the public regression contract.

## Risks
- Dump-based expectations can break after legitimate vectorizer refactors, pass renaming, or wording changes even when the generated code is still correct.
- Intrinsic wrappers often overfit exact instruction choice, so backend improvements that legally select an equivalent encoding may require test maintenance.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mtbm -fdump-tree-optimized"`.
- `dg-final` and related checks: 1 parsed directives; 0 raw assembler scans; 0 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 1 negative tree-dump scans; 0 expected diagnostics; 0 bogus-diagnostic guards.
- Representative matcher tokens: `link_error`.

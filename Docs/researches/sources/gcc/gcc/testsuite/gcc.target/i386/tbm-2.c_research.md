# Research: sources/gcc/gcc/testsuite/gcc.target/i386/tbm-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/tbm-2.c` is an x86 intrinsic-to-instruction mapping test. It calls target-specific builtins or intrinsics and then uses assembler scans to prove GCC lowers them to the expected machine instructions under the requested feature flags.

## Important APIs/Data Structures
- Defined functions: `func_bextri64, func_blcfill64, func_blci64, func_blcic64, func_blcmsk64, func_blcs64, func_blsfill64, func_blsic64, func_t1mskc64, func_tzmsk64`.

## Control Flow
Each helper is usually a one-intrinsic wrapper. That keeps the generated RTL and final assembler easy to attribute to a specific builtin expansion, immediate encoding, or register constraint, with minimal unrelated optimization noise.

## Dependencies
- Direct compile options: `"-O2 -mtbm"`.
- Headers used to expose target APIs or harness helpers: `x86intrin.h`.

## Integration Points
The critical integration point is the handoff from target headers and builtins into x86 builtin expansion and final instruction selection. `dg-final` assembler scans make the machine mnemonic, operand form, and sometimes immediate encoding part of the public regression contract.

## Risks
- Assembler scans are brittle against harmless mnemonic aliases, operand-order changes in emitted text, register allocation differences, or updated pretty-printing that preserves semantics.
- Intrinsic wrappers often overfit exact instruction choice, so backend improvements that legally select an equivalent encoding may require test maintenance.

## Test/Build Signals
- `dg-do`: `compile { target { ! ia32 } }`.
- `dg-options`: `"-O2 -mtbm"`.
- `dg-final` and related checks: 10 parsed directives; 10 raw assembler scans; 0 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 expected diagnostics; 0 bogus-diagnostic guards.
- Representative matcher tokens: `bextr\[^\ ]*(%|)rax, blcfill\[^\ ]*(%|)rax, blci\[^\ ]*(%|)rax, blcic\[^\ ]*(%|)rax, blcmsk\[^\ ]*(%|)rax`.

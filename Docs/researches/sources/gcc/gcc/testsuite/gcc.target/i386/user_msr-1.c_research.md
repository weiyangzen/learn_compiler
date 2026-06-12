# Research: sources/gcc/gcc/testsuite/gcc.target/i386/user_msr-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/user_msr-1.c` is an x86 intrinsic-to-instruction mapping test. It calls target-specific builtins or intrinsics and then uses assembler scans to prove GCC lowers them to the expected machine instructions under the requested feature flags.

## Important APIs/Data Structures
- Defined functions: `user_msr_test`.
- Target-facing builtins/intrinsics under test: `_urdmsr, _uwrmsr`.
- File-scope state or operands under test: `x, y`.

## Control Flow
Each helper is usually a one-intrinsic wrapper. That keeps the generated RTL and final assembler easy to attribute to a specific builtin expansion, immediate encoding, or register constraint, with minimal unrelated optimization noise.

## Dependencies
- Direct compile options: `"-musermsr -O2"`.
- Headers used to expose target APIs or harness helpers: `x86gprintrin.h`.

## Integration Points
The critical integration point is the handoff from target headers and builtins into x86 builtin expansion and final instruction selection. `dg-final` assembler scans make the machine mnemonic, operand form, and sometimes immediate encoding part of the public regression contract.

## Risks
- Assembler scans are brittle against harmless mnemonic aliases, operand-order changes in emitted text, register allocation differences, or updated pretty-printing that preserves semantics.
- Intrinsic wrappers often overfit exact instruction choice, so backend improvements that legally select an equivalent encoding may require test maintenance.

## Test/Build Signals
- `dg-do`: `compile { target { ! ia32 } }`.
- `dg-options`: `"-musermsr -O2"`.
- `dg-final` and related checks: 4 parsed directives; 0 raw assembler scans; 4 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 expected diagnostics; 0 bogus-diagnostic guards.
- Representative matcher tokens: `urdmsr\[ \ \]\%r\[a-z\]x, \%r\[a-z\]x, urdmsr\[ \ \]\\$6912, uwrmsr\[ \ \]\%r\[a-z\]x, \%r\[a-z\]x, uwrmsr\[ \ \]\%r\[a-z\]x, \\$6912`.

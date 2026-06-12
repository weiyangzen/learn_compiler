# Research: sources/gcc/gcc/testsuite/gcc.target/i386/vect-fmsubaddXXXps.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/vect-fmsubaddXXXps.c` is a runnable x86 regression that validates behavior, not just textual code generation. The file drives a small executable test harness so backend lowering and ABI details can be checked through observed results.

## Important APIs/Data Structures
- Defined functions: `check_fmsubadd, fma_test`.
- GCC attributes that shape semantics: `noipa`.

## Control Flow
The file follows a small harness pattern: set up data, call the function under test, and then validate the result in a target-specific `*_test` helper or `main`-equivalent hook. Any mismatch ends in `abort`, turning code-generation or ABI regressions into runtime failures.

## Dependencies
- Direct compile options: `"-O3 -mfma -save-temps"`.
- Effective-target guards: `fma`.
- Headers used to expose target APIs or harness helpers: `fma-check.h`.

## Integration Points
The test integrates frontend parsing, ABI lowering, optimization, and the DejaGnu runtime harness. Correctness depends on GCC preserving the intended calling convention and data layout all the way through executable code.

## Risks
- Assembler scans are brittle against harmless mnemonic aliases, operand-order changes in emitted text, register allocation differences, or updated pretty-printing that preserves semantics.
- Runtime ABI tests can expose target-specific differences in stack alignment, register passing, or feature availability, so they may fail on misconfigured simulators or unsupported hardware configurations.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O3 -mfma -save-temps"`.
- Effective-target requirements: `fma`.
- `dg-final` and related checks: 1 parsed directives; 1 raw assembler scans; 0 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 expected diagnostics; 0 bogus-diagnostic guards.
- Representative matcher tokens: `fmsubadd...ps`.

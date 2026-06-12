# Research: sources/gcc/gcc/testsuite/gcc.target/i386/vect-alignment-peeling-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/vect-alignment-peeling-1.c` is a runnable x86 regression that validates behavior, not just textual code generation. The file drives a small executable test harness so backend lowering and ABI details can be checked through observed results.

## Important APIs/Data Structures
- Defined functions: `foo1, foo2, foo3, foo4, foo5, main`.
- File-scope state or operands under test: `b`.
- GCC attributes that shape semantics: `noipa`.

## Control Flow
The file follows a small harness pattern: set up data, call the function under test, and then validate the result in a target-specific `*_test` helper or `main`-equivalent hook. Any mismatch ends in `abort`, turning code-generation or ABI regressions into runtime failures.

## Dependencies
- Direct compile options: `"-O3 -march=x86-64 -mtune=atom -fdump-tree-vect-details -save-temps"`.
- The test depends on GCC dump infrastructure because pass success is asserted through vect dump text, not only through emitted assembly.

## Integration Points
The test integrates frontend parsing, ABI lowering, optimization, and the DejaGnu runtime harness. Correctness depends on GCC preserving the intended calling convention and data layout all the way through executable code.

## Risks
- Assembler scans are brittle against harmless mnemonic aliases, operand-order changes in emitted text, register allocation differences, or updated pretty-printing that preserves semantics.
- Dump-based expectations can break after legitimate vectorizer refactors, pass renaming, or wording changes even when the generated code is still correct.
- Runtime ABI tests can expose target-specific differences in stack alignment, register passing, or feature availability, so they may fail on misconfigured simulators or unsupported hardware configurations.

## Test/Build Signals
- `dg-do`: `run { target lp64 }`.
- `dg-options`: `"-O3 -march=x86-64 -mtune=atom -fdump-tree-vect-details -save-temps"`.
- `dg-final` and related checks: 2 parsed directives; 0 raw assembler scans; 0 counted assembler scans; 1 negative assembler scans; 0 raw tree-dump scans; 1 counted tree-dump scans; 0 negative tree-dump scans; 0 expected diagnostics; 0 bogus-diagnostic guards.
- Representative matcher tokens: `Alignment of access forced using peeling, movup`.

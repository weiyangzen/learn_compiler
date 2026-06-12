# Research: sources/gcc/gcc/testsuite/gcc.target/i386/387-rint-inline-2.c

## Purpose
Test rint and related functions expanded inline for 387. rint should be expanded even when spurious "inexact" not allowed. In practice, `sources/gcc/gcc/testsuite/gcc.target/i386/387-rint-inline-2.c` is a codegen GCC testsuite case for the i386 target.

## Important APIs/Data Structures
- Preprocessor macros that generate test surface area: `TEST, FN_TESTS`.

## Control Flow
Most of the interesting flow is macro-generated. GCC expands the templates into many similarly structured helpers, and the testsuite inspects the resulting assembly, diagnostics, or optimizer choices.

## Dependencies
Direct `dg-options`: `"-O2 -mfancy-math-387 -mfpmath=387 -fno-fp-int-builtin-inexact"`.

## Integration Points
The main integration point is the i386/x86 backend, especially x87, 3DNow!, inline asm constraints, and old regression behavior. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence. Negative assembly scans are sensitive to harmless mnemonic aliases, peepholes, or pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mfancy-math-387 -mfpmath=387 -fno-fp-int-builtin-inexact"`.
- `dg-final` and scan summary: 1 parsed final directive(s), 0 raw assembler scan(s), 0 counted scan(s), 1 negative scan(s), 0 warning marker(s), and 0 error marker(s).

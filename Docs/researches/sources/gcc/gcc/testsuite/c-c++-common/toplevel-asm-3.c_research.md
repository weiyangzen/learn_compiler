# Research: sources/gcc/gcc/testsuite/c-c++-common/toplevel-asm-3.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets acceptance and lowering of top-level or extended `asm` constructs.

## Important APIs/Data Structures
- Locally defined functions: `asm`.
- Inline or top-level low-level constructs appear via `asm`.

## Control Flow
- Local function flow summary: `asm`: mostly straight-line expressions/returns. `asm`: mostly straight-line expressions/returns. `asm`: mostly straight-line expressions/returns. `asm`: mostly straight-line expressions/returns.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-O0"`; `dg-additional-options "-fno-pie" { target pie`; `dg-error "'\\\+' in output operand outside of a function"`; `dg-error "'&' in output operand outside of a function"`; `dg-error "'%' in output operand outside of a function"`; `dg-error "'%' in input operand outside of a function"`.
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-error "'\\\+' in output operand outside of a function"`; `dg-error "'&' in output operand outside of a function"`; `dg-error "'%' in output operand outside of a function"`; `dg-error "'%' in input operand outside of a function"`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-O0"`; `dg-additional-options "-fno-pie" { target pie`.

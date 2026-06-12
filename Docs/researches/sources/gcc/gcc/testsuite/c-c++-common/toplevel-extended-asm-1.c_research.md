# Research: sources/gcc/gcc/testsuite/c-c++-common/toplevel-extended-asm-1.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.

## Important APIs/Data Structures
- Locally defined functions: `asm_fn`.
- Inline or top-level low-level constructs appear via `asm`.

## Control Flow
- Local function flow summary: `asm_fn`: mostly straight-line expressions/returns.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-Wall"`; `dg-bogus "but never defined"`.

## Risks
- Primary risk is semantic drift between the narrow test pattern here and future compiler canonicalization or feature evolution.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-Wall"`.

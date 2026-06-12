# Research: sources/gcc/gcc/testsuite/c-c++-common/tm/inline-asm-2.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets transactional-memory parsing, diagnostics, or lowering paths.

## Important APIs/Data Structures
- Locally defined functions: `__attribute__`.
- Attributes appear in the source, including `transaction_callable`.
- Inline or top-level low-level constructs appear via `__asm__`.

## Control Flow
- Local function flow summary: `__attribute__`: calls `func`, `__asm__`.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fgnu-tm"`.

## Risks
- Primary risk is semantic drift between the narrow test pattern here and future compiler canonicalization or feature evolution.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fgnu-tm"`.

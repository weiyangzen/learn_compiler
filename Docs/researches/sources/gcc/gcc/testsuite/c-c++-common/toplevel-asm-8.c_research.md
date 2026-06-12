# Research: sources/gcc/gcc/testsuite/c-c++-common/toplevel-asm-8.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets acceptance and lowering of top-level or extended `asm` constructs.

## Important APIs/Data Structures
- Locally defined functions: `foo`.
- Inline or top-level low-level constructs appear via `asm`.

## Control Flow
- Local function flow summary: `foo`: calls `asm`.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-O0"`; `dg-error "'-' modifier used inside of a function"`; `dg-error "'-' modifier used inside of a function"`; `dg-error "'-' modifier used inside of a function"`; `dg-error "'-' modifier used inside of a function"`.
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-error "'-' modifier used inside of a function"`; `dg-error "'-' modifier used inside of a function"`; `dg-error "'-' modifier used inside of a function"`; `dg-error "'-' modifier used inside of a function"`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-O0"`.

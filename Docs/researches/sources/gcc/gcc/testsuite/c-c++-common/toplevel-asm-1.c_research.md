# Research: sources/gcc/gcc/testsuite/c-c++-common/toplevel-asm-1.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets acceptance and lowering of top-level or extended `asm` constructs.

## Important APIs/Data Structures
- Locally defined functions: `sizeof`, `foo`.
- Named data structures in local text: structs `S`; enums `E`.
- Compiler builtins exercised directly: `__builtin_offsetof`.
- Inline or top-level low-level constructs appear via `asm`.

## Control Flow
- Local function flow summary: `sizeof`: mostly straight-line expressions/returns. `foo`: mostly straight-line expressions/returns.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-O0"`; `dg-additional-options "-fno-pie" { target pie`.

## Risks
- Primary risk is semantic drift between the narrow test pattern here and future compiler canonicalization or feature evolution.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-O0"`; `dg-additional-options "-fno-pie" { target pie`.

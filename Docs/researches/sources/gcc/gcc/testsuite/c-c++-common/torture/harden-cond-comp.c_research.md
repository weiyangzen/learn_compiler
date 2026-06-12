# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/harden-cond-comp.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets hardening-oriented control-flow or conditional-branch instrumentation decisions.

## Important APIs/Data Structures
- Locally defined functions: `f`.
- Compiler builtins exercised directly: `__builtin_trap`.
- Inline or top-level low-level constructs appear via `__asm__`.

## Control Flow
- Local function flow summary: `f`: if x1.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fharden-conditional-branches -fharden-compares -fdump-tree-hardcbr -fdump-tree-hardcmp -ffat-lto-objects"`; `dg-final { scan-tree-dump-times "Splitting edge" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "Adding reversed compare" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "Splitting block" 2 "hardcmp"`; `dg-final { scan-tree-dump-times "Adding reversed compare" 2 "hardcmp"`; `dg-final { scan-tree-dump-times "__builtin_trap" 4 "hardcmp"`; ....
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-tree-dump-times "Splitting edge" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "Adding reversed compare" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "Splitting block" 2 "hardcmp"`; `dg-final { scan-tree-dump-times "Adding reversed compare" 2 "hardcmp"`; `dg-final { scan-tree-dump-times "__builtin_trap" 4 "hardcmp"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fharden-conditional-branches -fharden-compares -fdump-tree-hardcbr -fdump-tree-hardcmp -ffat-lto-objects"`.
- Post-build checks: `dg-final { scan-tree-dump-times "Splitting edge" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "Adding reversed compare" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "Splitting block" 2 "hardcmp"`; `dg-final { scan-tree-dump-times "Adding reversed compare" 2 "hardcmp"`; `dg-final { scan-tree-dump-times "__builtin_trap" 4 "hardcmp"`; `dg-final { scan-tree-dump-times {__asm__[(]"" : "=g" _[0-9]* : "0" i_[0-9]*[(]D[)][)][;][\n][ ]*if [(]i_[0-9]*[(]D[)] == 0[)]`; `dg-final { scan-tree-dump-times {if [(]_[0-9]* != 0[)]`; ....

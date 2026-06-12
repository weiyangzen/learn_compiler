# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/harden-cond.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets hardening-oriented control-flow or conditional-branch instrumentation decisions.

## Important APIs/Data Structures
- Locally defined functions: `f`.
- Compiler builtins exercised directly: `__builtin_trap`.

## Control Flow
- Local function flow summary: `f`: calls `f1`, `f2`.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fharden-conditional-branches -fdump-tree-hardcbr -ffat-lto-objects"`; `dg-final { scan-tree-dump-times "Splitting edge" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "Adding reversed compare" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "if \[(\]i_\[0-9\]*\[(\]D\[)\] < j_\[0-9\]*\[(\]D\[)\]\[)\]" 1 "hardcbr"`; `dg-final { scan-tree-dump-times "if \[(\]_\[0-9\]* >= _\[0-9\]*\[)\]" 2 "hardcbr"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-tree-dump-times "Splitting edge" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "Adding reversed compare" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "if \[(\]i_\[0-9\]*\[(\]D\[)\] < j_\[0-9\]*\[(\]D\[)\]\[)\]" 1 "hardcbr"`; `dg-final { scan-tree-dump-times "if \[(\]_\[0-9\]* >= _\[0-9\]*\[)\]" 2 "hardcbr"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fharden-conditional-branches -fdump-tree-hardcbr -ffat-lto-objects"`.
- Post-build checks: `dg-final { scan-tree-dump-times "Splitting edge" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "Adding reversed compare" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "__builtin_trap" 2 "hardcbr"`; `dg-final { scan-tree-dump-times "if \[(\]i_\[0-9\]*\[(\]D\[)\] < j_\[0-9\]*\[(\]D\[)\]\[)\]" 1 "hardcbr"`; `dg-final { scan-tree-dump-times "if \[(\]_\[0-9\]* >= _\[0-9\]*\[)\]" 2 "hardcbr"`.

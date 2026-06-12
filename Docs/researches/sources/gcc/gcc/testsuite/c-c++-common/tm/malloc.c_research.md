# Research: sources/gcc/gcc/testsuite/c-c++-common/tm/malloc.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets transactional-memory parsing, diagnostics, or lowering paths.

## Important APIs/Data Structures
- Locally defined functions: `foobar`.
- Compiler builtins exercised directly: `__builtin__ITM_malloc`, `__builtin__ITM_calloc`, `__builtin__ITM_free`.
- Inline or top-level low-level constructs appear via `__transaction_atomic`.

## Control Flow
- Local function flow summary: `foobar`: calls `malloc`, `calloc`, `free`.

## Dependencies
- System headers referenced: `<stdlib.h>`.
- Target/harness gating appears via directives such as `dg-skip-if "requires hosted libstdc++ for stdlib malloc" { ! hostedlib`; `dg-final { scan-tree-dump-times " malloc .666" 1 "tmmark" { target { ! { *-*-solaris2* && c++`; `dg-final { scan-tree-dump-times " std::malloc .666" 1 "tmmark" { target { *-*-solaris2* && c++`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fgnu-tm -fdump-tree-tmmark"`; `dg-skip-if "requires hosted libstdc++ for stdlib malloc" { ! hostedlib`; `dg-final { scan-tree-dump-times " malloc .666" 1 "tmmark" { target { ! { *-*-solaris2* && c++`; `dg-final { scan-tree-dump-times " std::malloc .666" 1 "tmmark" { target { *-*-solaris2* && c++`; `dg-final { scan-tree-dump-times "__builtin__ITM_malloc" 1 "tmmark"`; `dg-final { scan-tree-dump-times "__builtin__ITM_calloc" 1 "tmmark"`; `dg-final { scan-tree-dump-times "__builtin__ITM_free" 2 "tmmark"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-tree-dump-times " malloc .666" 1 "tmmark" { target { ! { *-*-solaris2* && c++`; `dg-final { scan-tree-dump-times " std::malloc .666" 1 "tmmark" { target { *-*-solaris2* && c++`; `dg-final { scan-tree-dump-times "__builtin__ITM_malloc" 1 "tmmark"`; `dg-final { scan-tree-dump-times "__builtin__ITM_calloc" 1 "tmmark"`; `dg-final { scan-tree-dump-times "__builtin__ITM_free" 2 "tmmark"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fgnu-tm -fdump-tree-tmmark"`.
- Post-build checks: `dg-final { scan-tree-dump-times " malloc .666" 1 "tmmark" { target { ! { *-*-solaris2* && c++`; `dg-final { scan-tree-dump-times " std::malloc .666" 1 "tmmark" { target { *-*-solaris2* && c++`; `dg-final { scan-tree-dump-times "__builtin__ITM_malloc" 1 "tmmark"`; `dg-final { scan-tree-dump-times "__builtin__ITM_calloc" 1 "tmmark"`; `dg-final { scan-tree-dump-times "__builtin__ITM_free" 2 "tmmark"`.
- Environment gating: `dg-skip-if "requires hosted libstdc++ for stdlib malloc" { ! hostedlib`.

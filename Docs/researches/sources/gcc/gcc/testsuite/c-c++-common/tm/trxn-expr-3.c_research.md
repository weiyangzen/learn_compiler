# Research: sources/gcc/gcc/testsuite/c-c++-common/tm/trxn-expr-3.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets transactional-memory parsing, diagnostics, or lowering paths.

## Important APIs/Data Structures
- Locally defined functions: `f2`.
- Inline or top-level low-level constructs appear via `__transaction_atomic`.

## Control Flow
- Local function flow summary: `f2`: calls `__transaction_atomic`.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fgnu-tm -O -fdump-tree-tmmark"`; `dg-final { scan-tree-dump-times "ITM_RU" 2 "tmmark"`; `dg-final { scan-tree-dump-times "ITM_commitTransaction" 4 "tmmark"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-tree-dump-times "ITM_RU" 2 "tmmark"`; `dg-final { scan-tree-dump-times "ITM_commitTransaction" 4 "tmmark"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fgnu-tm -O -fdump-tree-tmmark"`.
- Post-build checks: `dg-final { scan-tree-dump-times "ITM_RU" 2 "tmmark"`; `dg-final { scan-tree-dump-times "ITM_commitTransaction" 4 "tmmark"`.

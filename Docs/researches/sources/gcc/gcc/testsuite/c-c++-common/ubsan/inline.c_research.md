# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/inline.c

## Purpose
- UBSan test case focused on `vla-bound` behavior. The file drives GCC to either emit runtime diagnostics, traps, or optimized instrumentation patterns for a narrowly scoped undefined-behavior scenario.

## Important APIs/data structures
- `Functions`: do_not_sanitize, sanitize_this.
- `Low-level hooks`: attributes no_sanitize("undefined".

## Control flow
- `Internal flow`: `sanitize_this` -> do_not_sanitize.
- The executable path is secondary here; the decisive signal is whether GCC emits or suppresses the expected instrumentation, warning, or dump content during compilation.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=vla-bound -c -O3 -fdump-tree-optimized -ffat-lto-objects"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 1 dump/assembler scan(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.

## Test/build signals
- `Mode`: `dg-do compile` with 21 source line(s) in this file.
- `Options`: dg-options "-fsanitize=vla-bound -c -O3 -fdump-tree-optimized -ffat-lto-objects".
- `Harness signals`: 1 `dg-final` scan(s).

# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/adjust-args-6.c

## Purpose
Ensure that adjust_args is only applied when variant substitution happens. It validates lowering or tree-dump shape rather than only parse success. The main directive surface is omp declare, omp dispatch. Key clauses under test include declare, adjust_args, dispatch, declare variant.

## Important APIs/Data Structures
Top-level functions: `foo()`. Notable globals/macros: `extern int flag;`. Directive/API surface: `#pragma omp declare`, `#pragma omp dispatch`. Important clause/data-shape coverage: `declare`, `adjust_args`, `dispatch`, `declare variant`. Runtime/builtin touchpoints: `__builtin_omp_get_mapped_ptr`.

## Control Flow
Work is concentrated in `foo()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenMP front end parsing and lowering; device-pointer adjustment builtins/lowering hooks; dump passes: gimple.

## Integration Points
This test integrates with the DejaGnu harness through `dg-final` dump assertions, so it is coupled to GCC internal IR spelling and pass scheduling as well as front-end acceptance. The OpenMP `declare variant`/`dispatch` tests also integrate with mapped-pointer adjustment helpers, so they verify coordination between semantic analysis and gimplification of call arguments.

## Risks
Dump-based assertions are sensitive to IR formatting, pass renaming, and small lowering refactors that do not change user-visible behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-fdump-tree-gimple" }. Directive expectation mix: `dg-final` x5. Representative signals: `{ dg-do compile }` | `{ dg-additional-options "-fdump-tree-gimple" }` | `{ dg-final { scan-tree-dump-times "h \\(y\\);" 1 "gimple" } }` | `{ dg-final { scan-tree-dump-times "f \\(y\\);" 1 "gimple" } }`. Dump verification count: 5 `dg-final` assertion(s).

# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/adjust-args-2.c

## Purpose
OpenMP testsuite file covering omp declare, omp dispatch. It validates lowering or tree-dump shape rather than only parse success. The main directive surface is omp declare, omp dispatch. Key clauses under test include declare, adjust_args, dispatch, declare variant.

## Important APIs/Data Structures
Top-level functions: `test()`. Directive/API surface: `#pragma omp declare`, `#pragma omp dispatch`. Important clause/data-shape coverage: `declare`, `adjust_args`, `dispatch`, `declare variant`. Runtime/builtin touchpoints: `omp_get_default_device`, `__builtin_omp_get_mapped_ptr`.

## Control Flow
Work is concentrated in `test()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenMP front end parsing and lowering; OpenMP runtime device-query API declarations; device-pointer adjustment builtins/lowering hooks; dump passes: gimple.

## Integration Points
This test integrates with the DejaGnu harness through `dg-final` dump assertions, so it is coupled to GCC internal IR spelling and pass scheduling as well as front-end acceptance. The OpenMP `declare variant`/`dispatch` tests also integrate with mapped-pointer adjustment helpers, so they verify coordination between semantic analysis and gimplification of call arguments.

## Risks
Dump-based assertions are sensitive to IR formatting, pass renaming, and small lowering refactors that do not change user-visible behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-fdump-tree-gimple" }. Directive expectation mix: `dg-final` x6. Representative signals: `{ dg-do compile }` | `{ dg-additional-options "-fdump-tree-gimple" }` | `{ dg-final { scan-tree-dump-times "__builtin_omp_get_default_device \\(\\);" 3 "gimple" } }` | `{ dg-final { scan-tree-dump-times "D\.\[0-9]+ = __builtin_omp_get_mapped_ptr \\(&c, D\.\[0-9]+\\);" 2 "gimple" } }`. Dump verification count: 6 `dg-final` assertion(s).

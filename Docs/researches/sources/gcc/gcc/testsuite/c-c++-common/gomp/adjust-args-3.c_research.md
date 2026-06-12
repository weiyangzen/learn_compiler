# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/adjust-args-3.c

## Purpose
Do diagnostic check / dump check only; It validates lowering or tree-dump shape rather than only parse success. The main directive surface is omp declare, omp dispatch, omp target. Key clauses under test include declare, adjust_args, dispatch, declare variant, target, enter, exit.

## Important APIs/Data Structures
Top-level functions: `sub()`, `f()`, `main()`. Directive/API surface: `#pragma omp declare`, `#pragma omp dispatch`, `#pragma omp target`. Important clause/data-shape coverage: `declare`, `adjust_args`, `dispatch`, `declare variant`, `target`, `enter`, `exit`. Runtime/builtin touchpoints: `omp_get_default_device`, `omp_get_num_devices`, `__builtin_abort`, `__builtin_omp_get_mapped_ptr`.

## Control Flow
The file is organized as 3 helper/test functions (`sub`, `f`, `main`), usually one per variant or regression scenario. Syntactic flow markers in the source include 5 conditional site(s). Where `__builtin_abort` appears, the test contains a lightweight runtime oracle that fails if mapping or variant argument adjustment does not produce the expected host/device-visible value.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenMP front end parsing and lowering; OpenMP runtime device-query API declarations; device-pointer adjustment builtins/lowering hooks; dump passes: gimple.

## Integration Points
This test integrates with the DejaGnu harness through `dg-final` dump assertions, so it is coupled to GCC internal IR spelling and pass scheduling as well as front-end acceptance. The OpenMP `declare variant`/`dispatch` tests also integrate with mapped-pointer adjustment helpers, so they verify coordination between semantic analysis and gimplification of call arguments. Data clauses in these tests connect clause parsing to map-kind selection, struct-component bookkeeping, or device-resident symbol handling in later lowering passes.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. Dump-based assertions are sensitive to IR formatting, pass renaming, and small lowering refactors that do not change user-visible behavior. Runtime-style checks use `__builtin_abort`, so any target/runtime discrepancy immediately turns into a hard failure rather than a soft diagnostic mismatch.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-fdump-tree-gimple" }. Directive expectation mix: `dg-warning` x1, `dg-final` x4. Representative signals: `{ dg-additional-options "-fdump-tree-gimple" }` | `#pragma omp dispatch is_device_ptr(a), has_device_addr(b)  /* { dg-warning "'has_device_addr' for 'b' does not imply 'is_device_ptr' required for 'need_device_ptr' \\\[-Wopenmp\\\]" }` | `{ dg-final { scan-tree-dump-times "#pragma omp dispatch has_device_addr\\(b\\) is_device_ptr\\(a\\)" 1 "gimple" } }` | `{ dg-final { scan-tree-dump-times "__builtin_omp_get_mapped_ptr" 1 "gimple" } }`. Dump verification count: 4 `dg-final` assertion(s).

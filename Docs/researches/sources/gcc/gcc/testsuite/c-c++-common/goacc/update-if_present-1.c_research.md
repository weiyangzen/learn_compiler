# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/update-if_present-1.c

## Purpose
Test valid usages of the if_present clause. It validates lowering or tree-dump shape rather than only parse success. The main directive surface is acc update. Key clauses under test include present, if_present, self, update.

## Important APIs/Data Structures
Top-level functions: `t()`. Directive/API surface: `#pragma acc update`. Important clause/data-shape coverage: `present`, `if_present`, `self`, `update`.

## Control Flow
Work is concentrated in `t()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior. Syntactic flow markers in the source include 2 conditional site(s). The flow is mostly a sequence of `update`/data directives; ordering matters because the test differentiates valid clause placements from invalid ones and, in dump-based cases, inspects the lowered map kind.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering; OpenACC-to-OpenMP/tree-dump passes; dump passes: omplower.

## Integration Points
This test integrates with the DejaGnu harness through `dg-final` dump assertions, so it is coupled to GCC internal IR spelling and pass scheduling as well as front-end acceptance. Data clauses in these tests connect clause parsing to map-kind selection, struct-component bookkeeping, or device-resident symbol handling in later lowering passes.

## Risks
Dump-based assertions are sensitive to IR formatting, pass renaming, and small lowering refactors that do not change user-visible behavior.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-fdump-tree-omplower" }. Directive expectation mix: `dg-final` x8. Representative signals: `{ dg-additional-options "-fdump-tree-omplower" }` | `{ dg-final { scan-tree-dump-times "omp target oacc_update if_present map.from:a .len: 4.." 1 "omplower" } }` | `{ dg-final { scan-tree-dump-times "omp target oacc_update if_present async.-1. map.to:b .len: 4.." 1 "omplower" } }` | `{ dg-final { scan-tree-dump-times "omp target oacc_update if_present wait.4. map.from:c.1. .len: 12.." 1 "omplower" } }`. Dump verification count: 8 `dg-final` assertion(s).

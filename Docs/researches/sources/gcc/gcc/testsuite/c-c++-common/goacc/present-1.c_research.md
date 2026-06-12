# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/present-1.c

## Purpose
OpenACC testsuite file covering acc parallel. It validates lowering or tree-dump shape rather than only parse success. The main directive surface is acc parallel. Key clauses under test include present.

## Important APIs/Data Structures
Top-level functions: `f()`. Directive/API surface: `#pragma acc parallel`. Important clause/data-shape coverage: `present`.

## Control Flow
Work is concentrated in `f()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering; OpenACC-to-OpenMP/tree-dump passes; dump passes: original.

## Integration Points
This test integrates with the DejaGnu harness through `dg-final` dump assertions, so it is coupled to GCC internal IR spelling and pass scheduling as well as front-end acceptance. Data clauses in these tests connect clause parsing to map-kind selection, struct-component bookkeeping, or device-resident symbol handling in later lowering passes.

## Risks
Dump-based assertions are sensitive to IR formatting, pass renaming, and small lowering refactors that do not change user-visible behavior.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-fdump-tree-original" }. Directive expectation mix: `dg-final` x1. Representative signals: `{ dg-additional-options "-fdump-tree-original" }` | `{ dg-final { scan-tree-dump-times "#pragma acc parallel map\\(force_present:\\*\\(cp \\+ 7\\) \\\[len: 9]\\) map\\(firstprivate:cp \\\[pointer assign, bias: 7]\\)" 1 "original" } }`. Dump verification count: 1 `dg-final` assertion(s).

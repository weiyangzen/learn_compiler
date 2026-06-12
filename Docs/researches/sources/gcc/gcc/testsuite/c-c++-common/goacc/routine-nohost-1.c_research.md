# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/routine-nohost-1.c

## Purpose
Test OpenACC 'routine' with 'nohost' clause, valid use. It validates lowering or tree-dump shape rather than only parse success. The main directive surface is acc routine. Key clauses under test include nohost, routine.

## Important APIs/Data Structures
Top-level functions: `THREE()`, `NOTHING()`, `ADD()`. Directive/API surface: `#pragma acc routine`. Important clause/data-shape coverage: `nohost`, `routine`.

## Control Flow
The file is organized as 3 helper/test functions (`THREE`, `NOTHING`, `ADD`), usually one per variant or regression scenario. Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering; OpenACC-to-OpenMP/tree-dump passes; dump passes: oaccloops.

## Integration Points
This test integrates with the DejaGnu harness through `dg-final` dump assertions, so it is coupled to GCC internal IR spelling and pass scheduling as well as front-end acceptance. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage.

## Risks
Dump-based assertions are sensitive to IR formatting, pass renaming, and small lowering refactors that do not change user-visible behavior.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-fdump-tree-oaccloops" }. Directive expectation mix: `dg-final` x3. Representative signals: `{ dg-additional-options "-fdump-tree-oaccloops" }` | `{ dg-final { scan-tree-dump-times {(?n)^OpenACC routine '[^']*THREE[^']*' has 'nohost' clause\.$} 1 oaccloops } }` | `{ dg-final { scan-tree-dump-times {(?n)^OpenACC routine '[^']*NOTHING[^']*' has 'nohost' clause\.$} 1 oaccloops } }` | `{ dg-final { scan-tree-dump-times {(?n)^OpenACC routine '[^']*ADD[^']*' has 'nohost' clause\.$} 1 oaccloops } }`. Dump verification count: 3 `dg-final` assertion(s).

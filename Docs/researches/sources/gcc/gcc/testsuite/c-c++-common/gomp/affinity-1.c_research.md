# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/affinity-1.c

## Purpose
OpenMP testsuite file covering omp taskgroup, omp task. The source mostly exercises acceptance of valid directive combinations. The main directive surface is omp taskgroup, omp task. Key clauses under test include affinity.

## Important APIs/Data Structures
Top-level functions: `foo()`. Directive/API surface: `#pragma omp taskgroup`, `#pragma omp task`. Important clause/data-shape coverage: `affinity`.

## Control Flow
Work is concentrated in `foo()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior. For the OpenMP affinity cases, control flow is secondary to the clause expressions: the compiler mostly evaluates iterators, array sections, and type/range legality at parse/semantic time.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenMP front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The main risk is silent semantic drift: these short acceptance tests can keep compiling while the exact intended lowering or warning behavior changes elsewhere.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location.

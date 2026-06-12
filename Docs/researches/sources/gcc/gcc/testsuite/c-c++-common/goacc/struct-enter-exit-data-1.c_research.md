# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/struct-enter-exit-data-1.c

## Purpose
Check 'GOMP_MAP_STRUCT' mapping, and in particular that it gets removed from It validates lowering or tree-dump shape rather than only parse success. The main directive surface is acc enter, acc exit. Key clauses under test include copy, copyin, enter, copyout, exit.

## Important APIs/Data Structures
Top-level functions: `test()`. Data structures under test: `struct str`. Preprocessor items used by the test: `N`. Directive/API surface: `#pragma acc enter`, `#pragma acc exit`. Important clause/data-shape coverage: `copy`, `copyin`, `enter`, `copyout`, `exit`.

## Control Flow
Work is concentrated in `test()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering; OpenACC-to-OpenMP/tree-dump passes; dump passes: gimple.

## Integration Points
This test integrates with the DejaGnu harness through `dg-final` dump assertions, so it is coupled to GCC internal IR spelling and pass scheduling as well as front-end acceptance. Data clauses in these tests connect clause parsing to map-kind selection, struct-component bookkeeping, or device-resident symbol handling in later lowering passes.

## Risks
Dump-based assertions are sensitive to IR formatting, pass renaming, and small lowering refactors that do not change user-visible behavior.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-fdump-tree-gimple" }. Directive expectation mix: `dg-final` x2. Representative signals: `{ dg-additional-options "-fdump-tree-gimple" }` | `{ dg-final { scan-tree-dump {(?n)#pragma omp target oacc_enter_data map\(struct:s \[len: 4\]\) map\(to:s.a \[len: [0-9]+\]\) map\(alloc:s.b \[len: [0-9]+\]\) map\(alloc:s.c \[len: [0-9]+\]\) map\(to:s.f \[len: [0-9]+\]\) map\(to:\*[_0-9]+ \[len: [0-9]+\]\) map\(attach:s.b \[bias: 0\]\) map\(to:\*[_0-9]+ \[len: [0-9]+\]\) map\(attach:s.c \[bias: 0\]\)$} gimple } }` | `{ dg-final { scan-tree-dump {(?n)#pragma omp target oacc_exit_data map\(from:s.a \[len: [0-9]+\]\) map\(release:s.b \[len: [0-9]+\]\) map\(release:s.c \[len: [0-9]+\]\) map\(from:s.f \[len: [0-9]+\]\) map\(from:\*[_0-9]+ \[len: [0-9]+\]\) map\(detach:s.b \[bias: 0\]\) map\(from:\*[_0-9]+ \[len: [0-9]+\]\) map\(detach:s.c \[bias: 0\]\)$} gimple } }`. Dump verification count: 2 `dg-final` assertion(s).

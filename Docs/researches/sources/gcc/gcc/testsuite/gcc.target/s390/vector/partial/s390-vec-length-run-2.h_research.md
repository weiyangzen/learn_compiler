# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/partial/s390-vec-length-run-2.h

## Purpose
This file is a GCC s390 testsuite header fixture named `s390-vec-length-run-2.h` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector/partial`. It is meant to be included by sibling wrappers so one shared fixture can be rebuilt under several vectorization or ABI modes. It exists to lock down runtime harness scaffolding for validating partial-vectorized length test outputs. The visible callable surface is main.

## Important APIs/data structures
- Function definitions in the file: main.
- File-scope objects, TLS variables, or fixtures: N.
- Preprocessor-generated API surface: decl, run.
- Local macro definitions shaping semantics: decl, N1, run.
- Direct include dependencies: "s390-vec-length-2.h".
- Builtins used for layout, classification, failure, or arithmetic probing: __builtin_abort.

## Control flow
- The header contributes shared declarations, loops, or helper macros; includers supply the actual harness mode and scan expectations.
- Raw source flow-shaping constructs include 2 `for` loop(s), 1 `if` condition(s), 1 `return` site(s).
- Named entry points participating directly in this flow are main.

## Dependencies
- This helper header has no standalone harness mode; target gating and runtime requirements are inherited from includers.
- Source-level include dependencies: "s390-vec-length-2.h".
- Local macro definitions that shape the testcase: decl, N1, run.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Neighboring fixture headers or sibling source inclusions provide shared scaffolding via "s390-vec-length-2.h".
- Builtins like __builtin_abort connect the testcase to GCC front-end expansion rules and to hard failure reporting.
- As a shared header, its integration surface is primarily textual inclusion into multiple wrappers that vary optimization or vector-length settings.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.
- As a shared header fixture, one edit can fan out into many sibling failures while the header itself provides no standalone signal.
- Exact `vll`/`vstl` counts are sensitive to vectorizer heuristics and cleanup passes, which makes the tests valuable regressors but also somewhat brittle across intentional tuning.

## Test/build signals
- This helper header has no direct harness mode; build signals appear only when including testcases compile or run.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.

# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/depend-iterator-2.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite tests iterator modifiers inside `depend(...)` and ordered dependencies. It uses `depend-iterator-2.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `task`, `for`, `ordered`. Local helper/API symbols: `f1`, `f2`, `f3`. Important types or type aliases: `S`, `T`, `U`.

## Control Flow
Execution is driven through `f1`, `f2`, `f3` with OpenMP clauses attached directly to the key statements. The interesting control flow is not algorithmic work but whether the compiler accepts the clause grammar, binds names to the right loop/task context, and, when dump checks exist, lowers the construct to the expected internal representation.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-Wno-deprecated-openmp"`.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. Dependence-oriented files connect clause parsing to OpenMP task or ordered-loop semantic rules that are shared across the front end and middle end.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct.

## Test/Build Signals
The file encodes 33 expected `dg-error` diagnostics. Build flags of interest: `"-Wno-deprecated-openmp"`.

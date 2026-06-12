# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/doacross-1.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite validates `ordered doacross` / `depend` syntax and the required loop-nest semantics. It uses `doacross-1.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `for`, `ordered`. Local helper/API symbols: `foo`.

## Control Flow
Execution is driven through `foo` with OpenMP clauses attached directly to the key statements. The interesting control flow is not algorithmic work but whether the compiler accepts the clause grammar, binds names to the right loop/task context, and, when dump checks exist, lowers the construct to the expected internal representation.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fopenmp"`, `"-Wno-deprecated-openmp"`.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. Dependence-oriented files connect clause parsing to OpenMP task or ordered-loop semantic rules that are shared across the front end and middle end.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct. Loop-canonicalization and nesting diagnostics are sensitive to parser changes, especially around labels, attributes, and side statements in intervening code.

## Test/Build Signals
`dg-do` directives request `compile`. The file encodes 8 expected `dg-error` diagnostics. Build flags of interest: `"-fopenmp"`, `"-Wno-deprecated-openmp"`.

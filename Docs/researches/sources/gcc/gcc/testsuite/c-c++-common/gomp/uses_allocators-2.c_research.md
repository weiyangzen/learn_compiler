# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/uses_allocators-2.c

## Purpose
This OpenMP allocator test validates parsing and semantic handling of `uses_allocators` clauses in `uses_allocators-2.c`, ensuring the front end wires allocator syntax and restrictions into the testsuite harness.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `f`, `g`.
- Pragmas/constructs: `#pragma omp target uses_allocators(traits(trait) : my_alloc)  /* { dg-error "traits array 'trait' must be of 'const omp_alloctrait_t \\\[\\\]' type" } */`, `#pragma omp target uses_allocators(traits(trait) : my_alloc)`.
- Global state/declarations that carry the test condition: `int key`, `int value`.

## Control Flow
The source is split across 2 functions (f, g), each modeling a separate test case or helper path. Control flow is driven by OpenMP pragmas such as `omp target uses_allocators(traits(trait) : my_alloc)  /* { dg-error "traits array 'trait' must be of 'const omp_alloctrait_t \\\[\\\]' type" } */` and 1 additional pragma forms, with loops serving as syntax/semantic carriers for the transformation under test.

## Dependencies
- The key dependency is GCC OpenMP front-end support for the pragma forms embedded in the file; most tests do not need a full OpenMP runtime because compilation semantics are the primary signal.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `traits array 'trait' must be of 'const omp_alloctrait_t \\\[...`, `sorry, unimplemented: 'uses_allocators' clause`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.
- OpenMP transformation tests can become stale if canonical-loop rules, pragma grammar, or lowering diagnostics evolve without updating the expected inline messages.

## Test/Build Signals
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.

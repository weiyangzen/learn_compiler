# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/uses_allocators-1.c

## Purpose
This OpenMP allocator test validates parsing and semantic handling of `uses_allocators` clauses in `uses_allocators-1.c`, ensuring the front end wires allocator syntax and restrictions into the testsuite harness.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `f`, `g`.
- Pragmas/constructs: `#pragma omp target`, `#pragma omp allocate(a) allocator(my_alloc) /* { dg-message "sorry, unimplemented: '#pragma omp allocate' not yet supported" "" { target c++ } }  */`, `#pragma omp parallel allocate(allocator(my_alloc) : a) firstprivate(a) /* { dg-error "allocator 'my_alloc' in 'allocate' clause inside a target region must be specified in an 'uses_allocators' clause on the 'target' directive" "not yet implemented" { xfail *-*-* } } */`, `#pragma omp target uses_allocators(my_alloc)`, `#pragma omp allocate(a) allocator(my_alloc)  /* { dg-message "sorry, unimplemented: '#pragma omp allocate' not yet supported" "" { target c++ } }  */`, `#pragma omp parallel allocate(allocator(my_alloc) : a) firstprivate(a)`.
- Global state/declarations that carry the test condition: `int key`, `int value`, `int a`.
- External interfaces the file depends on: `omp_alloc`.

## Control Flow
The source is split across 2 functions (f, g), each modeling a separate test case or helper path. Control flow is driven by OpenMP pragmas such as `omp target` and 5 additional pragma forms, with loops serving as syntax/semantic carriers for the transformation under test.

## Dependencies
- Link-time or runtime symbols expected from elsewhere: `omp_alloc`.
- The key dependency is GCC OpenMP front-end support for the pragma forms embedded in the file; most tests do not need a full OpenMP runtime because compilation semantics are the primary signal.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `'my_alloc' in 'allocator' clause inside a target region must...`, `sorry, unimplemented: '#pragma omp allocate' not yet support...`, `allocator 'my_alloc' in 'allocate' clause inside a target re...`, `sorry, unimplemented: 'uses_allocators' clause`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.
- OpenMP transformation tests can become stale if canonical-loop rules, pragma grammar, or lowering diagnostics evolve without updating the expected inline messages.

## Test/Build Signals
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.

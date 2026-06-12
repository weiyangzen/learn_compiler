# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/uses_allocators-7.c

## Purpose
This OpenMP allocator test validates parsing and semantic handling of `uses_allocators` clauses in `uses_allocators-7.c`, ensuring the front end wires allocator syntax and restrictions into the testsuite harness.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `f`.
- Pragmas/constructs: `#pragma omp target uses_allocators(my, omp_default_mem_alloc, omp_null_allocator)  // OK`, `#pragma omp target uses_allocators(my) firstprivate(my) // { dg-error "'my' appears more than once in data clauses" }`, `#pragma omp target private(my) uses_allocators(my) // { dg-error "'my' appears more than once in data clauses" }`, `#pragma omp target uses_allocators(my3)`, `#pragma omp target uses_allocators(s.a1)`, `#pragma omp target uses_allocators(my4)`, ....
- User-defined types and data shapes: `omp_uintptr_t`, `struct t`.

## Control Flow
The file is organized around `f`, which contains the entire test scenario. Control flow is driven by OpenMP pragmas such as `omp target uses_allocators(my, omp_default_mem_alloc, omp_null_allocator)  // OK` and 7 additional pragma forms, with loops serving as syntax/semantic carriers for the transformation under test.

## Dependencies
- The key dependency is GCC OpenMP front-end support for the pragma forms embedded in the file; most tests do not need a full OpenMP runtime because compilation semantics are the primary signal.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `'my' appears more than once in data clauses`, `expected '\\)' before '\\.' token`, `allocator 's' must be of 'omp_allocator_handle_t' type`, `allocator 'my4' must be of 'omp_allocator_handle_t' type`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.
- OpenMP transformation tests can become stale if canonical-loop rules, pragma grammar, or lowering diagnostics evolve without updating the expected inline messages.

## Test/Build Signals
- Primary harness action: `compile`.
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.

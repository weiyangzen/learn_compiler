# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/unroll-2.c

## Purpose
This OpenMP loop transformation test covers `#pragma omp unroll` behavior in `unroll-2.c`, checking how GCC models unrolled iteration spaces, canonical loops, or expected diagnostics for the specific loop forms embedded in the file.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `test`.
- Pragmas/constructs: `#pragma omp unroll partial`, `#pragma omp unroll full /* { dg-error "generated loop of 'unroll' construct without 'partial' clause does not have canonical form" } */`, `#pragma omp for`, `#pragma omp unroll full`, `#pragma omp unroll partial partial /* { dg-error "too many 'partial' clauses" } */`, `#pragma omp unroll full full /* { dg-error "too many 'full' clauses" } */`, ....
- Global state/declarations that carry the test condition: `int i`, `int sum = 0`.
- External interfaces the file depends on: `dummy`.

## Control Flow
The file is organized around `test`, which contains the entire test scenario. Control flow is driven by OpenMP pragmas such as `omp unroll partial` and 23 additional pragma forms, with loops serving as syntax/semantic carriers for the transformation under test. It contains 24 `for` loop(s), which GCC must parse, canonicalize, or instrument exactly as the inline directives expect.

## Dependencies
- Link-time or runtime symbols expected from elsewhere: `dummy`.
- The key dependency is GCC OpenMP front-end support for the pragma forms embedded in the file; most tests do not need a full OpenMP runtime because compilation semantics are the primary signal.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `generated loop of 'unroll' construct without 'partial' claus...`, `too many 'partial' clauses`, `too many 'full' clauses`, `expected an OpenMP clause before '\\\(' token`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.
- OpenMP transformation tests can become stale if canonical-loop rules, pragma grammar, or lowering diagnostics evolve without updating the expected inline messages.

## Test/Build Signals
- Primary harness action: `compile { target { c || c++11`.
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.

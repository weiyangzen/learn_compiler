# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/tile-13.c

## Purpose
This OpenMP parsing/semantics test exercises `#pragma omp tile` handling in `tile-13.c`, using nested loop snippets to confirm GCC accepts or rejects tiling patterns as directed by inline `dg-*` expectations.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `test`.
- Pragmas/constructs: `#pragma omp for`, `#pragma omp tile sizes(1, 2) /* { dg-error "non-rectangular 'tile'" "" { target c } } */`, `#pragma omp for collapse(2)`, `#pragma omp tile sizes(1) /* { dg-error "'tile' construct generates 1 loops with canonical form but 2 loops are needed" } */`, `#pragma omp for collapse(3)`, `#pragma omp tile sizes(1, 2) /* { dg-error "'tile' construct generates 2 loops with canonical form but 3 loops are needed" } */`, ....
- External interfaces the file depends on: `dummy`.

## Control Flow
The file is organized around `test`, which contains the entire test scenario. Control flow is driven by OpenMP pragmas such as `omp for` and 9 additional pragma forms, with loops serving as syntax/semantic carriers for the transformation under test. It contains 18 `for` loop(s), which GCC must parse, canonicalize, or instrument exactly as the inline directives expect.

## Dependencies
- Link-time or runtime symbols expected from elsewhere: `dummy`.
- The key dependency is GCC OpenMP front-end support for the pragma forms embedded in the file; most tests do not need a full OpenMP runtime because compilation semantics are the primary signal.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `non-rectangular 'tile'`, `'tile' construct generates 1 loops with canonical form but 2...`, `'tile' construct generates 2 loops with canonical form but 3...`, `not enough nested loops`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.
- OpenMP transformation tests can become stale if canonical-loop rules, pragma grammar, or lowering diagnostics evolve without updating the expected inline messages.

## Test/Build Signals
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.

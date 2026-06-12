# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/tile-11.c

## Purpose
This OpenMP parsing/semantics test exercises `#pragma omp tile` handling in `tile-11.c`, using nested loop snippets to confirm GCC accepts or rejects tiling patterns as directed by inline `dg-*` expectations.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `test`.
- Pragmas/constructs: `#pragma omp tile sizes(0) /* { dg-error "'sizes' argument needs positive integral constant" } */`, `#pragma omp tile sizes(-1) /* { dg-error "'sizes' argument needs positive integral constant" } */`, `#pragma omp tile sizes() /* { dg-error "expected expression before" "" { target c} } */`, `#pragma omp tile sizes(,) /* { dg-error "expected expression before" "" { target c } } */`, `#pragma omp tile sizes(1,2 /* { dg-error "expected '\\\)' before end of line" "" { target c } } */`, `#pragma omp tile sizes /* { dg-error "expected '\\\(' before end of line" } */`, ....
- Global state/declarations that carry the test condition: `int s`.
- External interfaces the file depends on: `dummy`.

## Control Flow
The file is organized around `test`, which contains the entire test scenario. Control flow is driven by OpenMP pragmas such as `omp tile sizes(0) /* { dg-error "'sizes' argument needs positive integral constant" } */` and 19 additional pragma forms, with loops serving as syntax/semantic carriers for the transformation under test. It contains 26 `for` loop(s), which GCC must parse, canonicalize, or instrument exactly as the inline directives expect.

## Dependencies
- Link-time or runtime symbols expected from elsewhere: `dummy`.
- The key dependency is GCC OpenMP front-end support for the pragma forms embedded in the file; most tests do not need a full OpenMP runtime because compilation semantics are the primary signal.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `'sizes' argument needs positive integral constant`, `expected expression before`, `expected primary-expression before`, `expected '\\\)' before end of line`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.
- OpenMP transformation tests can become stale if canonical-loop rules, pragma grammar, or lowering diagnostics evolve without updating the expected inline messages.

## Test/Build Signals
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.

# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/unroll-non-rect-2.c

## Purpose
This OpenMP loop transformation test covers `#pragma omp unroll` behavior in `unroll-non-rect-2.c`, checking how GCC models unrolled iteration spaces, canonical loops, or expected diagnostics for the specific loop forms embedded in the file.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `test1`, `test2`.
- Pragmas/constructs: `#pragma omp target parallel for collapse(2)`, `#pragma omp unroll partial`.
- Global state/declarations that carry the test condition: `int i,j`.
- External interfaces the file depends on: `dummy`.

## Control Flow
The source is split across 2 functions (test1, test2), each modeling a separate test case or helper path. Control flow is driven by OpenMP pragmas such as `omp target parallel for collapse(2)` and 1 additional pragma forms, with loops serving as syntax/semantic carriers for the transformation under test. It contains 4 `for` loop(s), which GCC must parse, canonicalize, or instrument exactly as the inline directives expect.

## Dependencies
- Link-time or runtime symbols expected from elsewhere: `dummy`.
- The key dependency is GCC OpenMP front-end support for the pragma forms embedded in the file; most tests do not need a full OpenMP runtime because compilation semantics are the primary signal.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `non-rectangular loops from generated loops unsupported`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.
- OpenMP transformation tests can become stale if canonical-loop rules, pragma grammar, or lowering diagnostics evolve without updating the expected inline messages.

## Test/Build Signals
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.

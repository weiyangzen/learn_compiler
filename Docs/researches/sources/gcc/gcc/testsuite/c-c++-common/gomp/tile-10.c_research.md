# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/tile-10.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `for`, `tile`; driven through routines `test1`, `test2`, `test3`, `test4`, `test5`, `test6`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp for collapse(4) private (i, j, k, l) /* { dg-error "the same loop iteration variables 'i' used in multiple associated loops" "" { target c } } */`; `#pragma omp tile sizes (2, 2, 2)`; `#pragma omp tile sizes (3, 3)`; `#pragma omp tile sizes (4)`; `#pragma omp for collapse(4) private (i, j, k, l) /* { dg-error "outer iteration variable 'i' used in initializer expression has type other than 'int'" "" { target c } } */`; `#pragma omp tile sizes (2, 2, 2)`; `#pragma omp tile sizes (3, 3)`; `#pragma omp tile sizes (4)`; ...
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- Top-level routines: `test1`, `test2`, `test3`, `test4`, `test5`, `test6`.
- The file sequences 24 OpenMP pragma lines around 24 loop constructs.
- DejaGnu annotations turn the control path into an oracle with 5 unique expected error patterns, 1 compiler note/message expectation.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- No file-local `dg-options` override is present, so the test relies on the default harness configuration for this directory.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Loop-oriented pragmas connect the case to canonical loop analysis, structured block validation, and OpenMP lowering for iteration spaces.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `the same loop iteration variables 'i' used in multiple associated loops`; `outer iteration variable 'i' used in initializer expression has type other than 'int'`; `non-rectangular loops from generated loops unsupported`.
- Loop-form rules are sensitive to canonicalization details, so parser or gimplification changes can affect clause legality and structured-block checks.

## Test/Build Signals
- Source size signal: 90 lines, 24 OpenMP pragma occurrences.
- No explicit `dg-do` annotation appears in the file; the effective action comes from directory defaults or surrounding testsuite policy.
- Expected diagnostic signals: 5 unique `dg-error` patterns, 1 `dg-message` pattern.

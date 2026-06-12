# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/pragma-5.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `error`; driven through routine `f`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp error severity(warning) message ("Test") at(compilation)`
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- Top-level routines: `f`.
- The file sequences 1 OpenMP pragma line.
- DejaGnu annotations turn the control path into an oracle with 1 warning expectation.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- Compiler options requested by the source: `-fdump-tree-original`.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- `dg-final` dump scanning integrates the source with GCC internal dump output, so both parsing and later tree representation matter.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `35:'pragma omp error' encountered: Test`.
- Tree-dump matching is brittle with respect to internal formatting or pragma reordering, not just true semantic regressions.

## Test/Build Signals
- Source size signal: 23 lines, 1 OpenMP pragma occurrence.
- No explicit `dg-do` annotation appears in the file; the effective action comes from directory defaults or surrounding testsuite policy.
- Requested compiler flags: `-fdump-tree-original`.
- Expected diagnostic signals: 1 `dg-warning` pattern.
- Final verification directives: `scan-tree-dump "const char \\* str = \\(const char \\*\\) \"\\\\\"1,2\\\\\" ; _Pragma \\( \\\\\"   omp\\\\t\\\\terror severity   \\(warning\\)\\\\tmessage \\(\\\\\\\\\\\\\"Test\\\\\\\\\\\\\"\\) at\\(compilation\\)\\\\\" \\)\";" "original"`.

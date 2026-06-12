# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/pr104434-const.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/pr104434-const.c` is a large reduced reproducer around leak reasoning in LAPACKE-style cleanup code. It uses multiple temporary allocations and `goto`-based exits to distinguish safe cleanup from false leak reports, with the key expectation `bogus:leak of 'q_t', bogus:leak of 'pt_t'`.

## Important APIs/Data Structures
Defined entry points/helpers: `lapack_int LAPACKE_cgbbrd_work( int matrix_layout, char vect, lapack_int m, lapack_int n, lapack_int ncc, lapack_int kl, lapack_int ku, lapack_complex_float* ab, lapack_int ldab, float* d, float* e, lapack_complex_float* q, lapack_int ldq, lapack_complex_float* pt, lapack_int ldpt, lapack_complex_float* c, lapack_int ldc, lapack_complex_float* work, float* rwork ) {`. Important called APIs/builtins: `LAPACKE_lsame`, `MAX`, `LAPACKE_xerbla`, `LAPACKE_cge_trans`, `LAPACKE_free`, `LAPACKE_malloc`, `LAPACKE_cgb_trans`, `LAPACK_cgbbrd`. Direct includes: `#include "pr104434.h"`.

## Control Flow
Control-flow shape: if x23, for x1, goto x4, return x5. The key path is negative: the source encodes a shape that previously triggered a false positive, and the `dg-bogus` marker asserts that the path should now compile cleanly. `goto`-based cleanup/dispatch is part of the reduced shape and is relevant to state merging.

## Dependencies
Header dependencies are only what the file includes directly: `#include "pr104434.h"`. Local companion sources/headers referenced by name: `sources/gcc/gcc/testsuite/gcc.dg/analyzer/pr104434.h`. Test-harness dependencies are expressed with dg directives such as `dg-additional-options`, `dg-bogus`, `dg-bogus`.

## Integration Points
The file integrates with the analyzer's interprocedural purity/const assumptions: the `const` vs non-`const` declaration of `LAPACKE_lsame` changes how path pruning and leak reasoning behave.

## Risks
Because the file carries `dg-bogus` expectations, regressions may reappear as false positives if state merging, purity inference, or target-specific lowering changes.

## Test/Build Signals
The file has 3 dg directives/expectation lines, including 0 warning matchers, 0 note/path matchers, and 2 bogus guards. Negative build signal: diagnostics named by `dg-bogus` must stay absent.

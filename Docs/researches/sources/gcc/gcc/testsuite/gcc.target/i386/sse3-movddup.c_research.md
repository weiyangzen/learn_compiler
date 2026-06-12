# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse3-movddup.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/sse3-movddup.c` is a run-time `SSE3` regression test built around `sse3-movddup`. It executes intrinsic-driven vector or scalar operations and aborts if the observed result diverges from the expected software model.

## Important APIs/Data Structures
- Functions present: sse3_test_movddup_mem, sse3_test_movddup_reg, sse3_test_movddup_reg_subsume_unaligned, sse3_test_movddup_reg_subsume_ldsd, sse3_test_movddup_reg_subsume, chk_pd, TEST.
- Intrinsics under test: _mm_loaddup_pd, _mm_storeu_pd, _mm_loadu_pd, _mm_mul_pd, _mm_movedup_pd, _mm_load_sd, _mm_load_pd.
- Key vector/types/aggregates: __m128d.
- Important macros/constants: CHECK_H, TEST.
- Notable attributes: aligned(16.

## Control Flow
The test follows a straight-line harness style: initialize inputs, invoke the intrinsic wrapper/helper, compare against a scalar expectation, and abort on mismatch. The source uses 2 loop construct(s) to sweep multiple vectors, lanes, or randomized inputs. Most of the work is concentrated in the feature-specific `*_test` routine rather than `main`.

## Dependencies
- Headers included directly: <pmmintrin.h>.
- `dg-options`: "-O2 -msse3 -mfpmath=sse".
- `dg-require-effective-target`: sse3.
- External integration is through the GCC testsuite/DejaGnu driver rather than project-local runtime libraries.

## Integration Points
The main integration target is GCC's i386/x86 backend, especially how it lowers `SSE3` source patterns under the file's fixed options. For runtime cases, the integration boundary is the host feature gate plus intrinsic lowering into executable instructions that preserve the scalar reference model.

## Risks
- Runtime intrinsic tests can fail because of host-feature gating, alignment assumptions, or exact floating-point lane comparisons.
- Intrinsic wrappers without an external harness depend on the compiler preserving the expected header mapping and operand typing.

## Test/Build Signals
- `dg-do`: run.
- `dg-options`: "-O2 -msse3 -mfpmath=sse".
- `dg-require-effective-target`: sse3.
- Scan directives: assembler=0, assembler-times=0, assembler-not=0, tree=0, tree-times=0, tree-not=0, rtl=0, rtl-times=0, rtl-not=0, function-bodies=0.
- Diagnostic expectations: warnings=0, errors=0.

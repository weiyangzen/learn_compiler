# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse4_2-psraq-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/sse4_2-psraq-1.c` is a run-time `SSE4.2` regression test built around `sse4_2-psraq-1`. It executes intrinsic-driven vector or scalar operations and aborts if the observed result diverges from the expected software model.

## Important APIs/Data Structures
- Functions present: none.
- Important macros/constants: CHECK_H, TEST.

## Control Flow
The test follows a straight-line harness style: initialize inputs, invoke the intrinsic wrapper/helper, compare against a scalar expectation, and abort on mismatch.

## Dependencies
- Headers included directly: "sse2-psraq-1.c".
- `dg-options`: "-O2 -msse4.2 -mno-avx".
- `dg-require-effective-target`: sse4.
- External integration is through the GCC testsuite/DejaGnu driver rather than project-local runtime libraries.

## Integration Points
The main integration target is GCC's i386/x86 backend, especially how it lowers `SSE4.2` source patterns under the file's fixed options. The file also plugs into nearby testsuite helpers via local includes such as "sse2-psraq-1.c". For runtime cases, the integration boundary is the host feature gate plus intrinsic lowering into executable instructions that preserve the scalar reference model.

## Risks
- Runtime intrinsic tests can fail because of host-feature gating, alignment assumptions, or exact floating-point lane comparisons.
- The explicit AVX disable means instruction-set promotion bugs are part of the regression surface.

## Test/Build Signals
- `dg-do`: run.
- `dg-options`: "-O2 -msse4.2 -mno-avx".
- `dg-require-effective-target`: sse4.
- Scan directives: assembler=0, assembler-times=0, assembler-not=0, tree=0, tree-times=0, tree-not=0, rtl=0, rtl-times=0, rtl-not=0, function-bodies=0.
- Diagnostic expectations: warnings=0, errors=0.

# Research: sources/gcc/gcc/testsuite/gcc.target/i386/ssetype-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/ssetype-2.c` is a compile-only `SSE vector typing` code-generation/regression test. It shapes a narrow source pattern so DejaGnu scan directives can verify instruction selection, ABI decisions, or optimizer output in the i386 backend. The leading comment highlights: Verify that we generate proper instruction without memory operand..

## Important APIs/Data Structures
- Functions present: t1, t2, t3, t4.
- Intrinsics under test: _mm_sqrt_pd, _mm_and_pd, _mm_andnot_pd, _mm_or_pd, _mm_xor_pd.
- Key vector/types/aggregates: __m128d.

## Control Flow
Control flow is intentionally minimal. The helper function bodies exist mainly to force GCC to materialize a particular expression, builtin, or ABI case for later assembler/tree/RTL scanning.

## Dependencies
- Headers included directly: <xmmintrin.h>.
- `dg-options`: "-O2 -msse2 -march=k8".
- `dg-require-effective-target`: none.
- Other DejaGnu directives observed: dg-final, dg-skip-if.
- External integration is through the GCC testsuite/DejaGnu driver rather than project-local runtime libraries.

## Integration Points
The main integration target is GCC's i386/x86 backend, especially how it lowers `SSE vector typing` source patterns under the file's fixed options. Assembler scan directives tie the source to exact mnemonic selection or prohibition, so backend combine/reload changes surface immediately.

## Risks
- Scan-based tests are brittle when instruction names, dump formatting, or harmless optimization reshaping changes.
- Intrinsic wrappers without an external harness depend on the compiler preserving the expected header mapping and operand typing.

## Test/Build Signals
- `dg-do`: compile.
- `dg-options`: "-O2 -msse2 -march=k8".
- `dg-require-effective-target`: none.
- Scan directives: assembler=4, assembler-times=0, assembler-not=1, tree=0, tree-times=0, tree-not=0, rtl=0, rtl-times=0, rtl-not=0, function-bodies=0.
- Diagnostic expectations: warnings=0, errors=0.

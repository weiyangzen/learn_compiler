# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse4_2-pcmpstr.h

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/sse4_2-pcmpstr.h` is a reusable SSE4.2 test helper header. It centralizes reference computations, macros, or shared data used by multiple adjacent tests in this subset.

## Important APIs/Data Structures
- Functions present: override_invalid, calc_matrix, calc_res, cmp_flags, cmp_indexed, cmp_masked, calc_str_len, cmp_ei, cmp_ii, cmp_em, and 1 more.
- Key vector/types/aggregates: __m128i.
- Important macros/constants: CFLAG, ZFLAG, SFLAG, OFLAG, AFLAG, PFLAG, PCMPSTR_EQ, PCMPSTR_RNG.

## Control Flow
The source has little dynamic behavior; each function is a compact pattern carrier for the compiler. It still contains 21 loop construct(s), which suggests the pattern was easiest to express with small iteration rather than repeated statements.

## Dependencies
- Headers included directly: <nmmintrin.h>, <string.h>.
- `dg-options`: none.
- `dg-require-effective-target`: none.
- External integration is through the GCC testsuite/DejaGnu driver rather than project-local runtime libraries.

## Integration Points
The main integration target is GCC's i386/x86 backend, especially how it lowers `SSE4.2` source patterns under the file's fixed options. As a header, its stable contract is the macros/functions it exports to sibling test translation units, plus any CPUID/OS gating logic embedded in the harness.

## Risks
- The file is small, but it still encodes backend expectations that can shift under optimizer, ABI, or intrinsic-expansion refactors.

## Test/Build Signals
- `dg-do`: none.
- `dg-options`: none.
- `dg-require-effective-target`: none.
- Scan directives: assembler=0, assembler-times=0, assembler-not=0, tree=0, tree-times=0, tree-not=0, rtl=0, rtl-times=0, rtl-not=0, function-bodies=0.
- Diagnostic expectations: warnings=0, errors=0.

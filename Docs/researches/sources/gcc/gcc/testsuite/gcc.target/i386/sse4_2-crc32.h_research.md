# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse4_2-crc32.h

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/sse4_2-crc32.h` is a reusable SSE4.2 test helper header. It centralizes reference computations, macros, or shared data used by multiple adjacent tests in this subset.

## Important APIs/Data Structures
- Functions present: shift_mem_by1, do_div, calc_rem, reverse_bits, shift_mem, xor_mem, compute_crc32, sse4_2_test.
- Important macros/constants: POLYNOMIAL, MAX_BUF, NUM.

## Control Flow
The source has little dynamic behavior; each function is a compact pattern carrier for the compiler. It still contains 10 loop construct(s), which suggests the pattern was easiest to express with small iteration rather than repeated statements. `abort` appears 1 time(s), indicating a latent runtime oracle if the file is built as an executable test.

## Dependencies
- Headers included directly: "sse4_2-check.h", <nmmintrin.h>, <string.h>.
- `dg-options`: none.
- `dg-require-effective-target`: none.
- External integration is through the GCC testsuite/DejaGnu driver rather than project-local runtime libraries.

## Integration Points
The main integration target is GCC's i386/x86 backend, especially how it lowers `SSE4.2` source patterns under the file's fixed options. The file also plugs into nearby testsuite helpers via local includes such as "sse4_2-check.h". As a header, its stable contract is the macros/functions it exports to sibling test translation units, plus any CPUID/OS gating logic embedded in the harness.

## Risks
- The file is small, but it still encodes backend expectations that can shift under optimizer, ABI, or intrinsic-expansion refactors.

## Test/Build Signals
- `dg-do`: none.
- `dg-options`: none.
- `dg-require-effective-target`: none.
- Scan directives: assembler=0, assembler-times=0, assembler-not=0, tree=0, tree-times=0, tree-not=0, rtl=0, rtl-times=0, rtl-not=0, function-bodies=0.
- Diagnostic expectations: warnings=0, errors=0.

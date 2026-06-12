# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse4_1-phminposuw-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/sse4_1-phminposuw-3.c` is a compile-only `SSE4.1` code-generation/regression test. It shapes a narrow source pattern so DejaGnu scan directives can verify instruction selection, ABI decisions, or optimizer output in the i386 backend.

## Important APIs/Data Structures
- Functions present: none.

## Control Flow
Control flow is intentionally minimal. The helper function bodies exist mainly to force GCC to materialize a particular expression, builtin, or ABI case for later assembler/tree/RTL scanning.

## Dependencies
- Headers included directly: "sse4_1-phminposuw-2.c".
- `dg-options`: "-O3 -msse4.1 -mno-avx2".
- `dg-require-effective-target`: none.
- Other DejaGnu directives observed: dg-final.
- External integration is through the GCC testsuite/DejaGnu driver rather than project-local runtime libraries.

## Integration Points
The main integration target is GCC's i386/x86 backend, especially how it lowers `SSE4.1` source patterns under the file's fixed options. The file also plugs into nearby testsuite helpers via local includes such as "sse4_1-phminposuw-2.c". Assembler scan directives tie the source to exact mnemonic selection or prohibition, so backend combine/reload changes surface immediately.

## Risks
- Scan-based tests are brittle when instruction names, dump formatting, or harmless optimization reshaping changes.
- The explicit AVX disable means instruction-set promotion bugs are part of the regression surface.

## Test/Build Signals
- `dg-do`: compile.
- `dg-options`: "-O3 -msse4.1 -mno-avx2".
- `dg-require-effective-target`: none.
- Scan directives: assembler=1, assembler-times=0, assembler-not=0, tree=0, tree-times=0, tree-not=0, rtl=0, rtl-times=0, rtl-not=0, function-bodies=0.
- Diagnostic expectations: warnings=0, errors=0.

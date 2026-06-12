# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/and-le.c

## Purpose
This is a little-endian vector-mask code-generation test built from `__builtin_shuffle`. It checks that certain lane-selection shuffles are recognized as plain vector `and` operations with the right synthesized constants, and that the constant shape changes correctly with endianness.

## Important APIs/Data Structures
The key data structures are the vector typedefs (`v4hi`, `v8qi`, `v4si`, `v4sf`, `v8hi`, `v16qi`) and the family of functions `f_*`, `g_*`, and `h_*` that encode shuffle masks. There are no intrinsics; GCC vector extensions and `__builtin_shuffle` drive the test. Locally visible functions: `f_v4hi`; `g_v4hi`; `f_v8hi`; `f_v4si`; `g_v4si`; `h_v4si`; `f_v4sf`; `f_v8qi`; `f_v16qi`; `v`; `__builtin_shuffle`; `d`. Important local types: `typedef short v4hi __attribute__ ((vector_size (8)));`; `typedef char v8qi __attribute__ ((vector_size (8)));`; `typedef int v4si __attribute__ ((vector_size (16)));`; `typedef float v4sf __attribute__ ((vector_size (16)));`; `typedef short v8hi __attribute__ ((vector_size (16)));`; `typedef char v16qi __attribute__ ((vector_size (16)));`. Notable builtin/intrinsic calls: `vector_size`; `__builtin_shuffle`.

## Control Flow
Each function returns a shuffle between an input vector and a zero vector. The comment blocks ahead of each function serve as regex expectations, and `check-function-bodies` confirms that the backend turns the shuffle into `movi`/`mvni` plus `and` instead of a generic permute sequence.

## Dependencies
Dependencies are only the vector extension syntax and the endianness option in `dg-options`. The file is self-contained and does not use external headers or harness templates.

## Integration Points
It integrates with the vector lowering and constant-materialization logic in the AArch64 backend. The distinction between the BE and LE files is itself the integration point: the same source pattern must map to different masks depending on byte ordering.

## Risks
These tests are regex-heavy and closely tied to exact constant encodings, so even equivalent alternative materialization sequences can fail them. The endian split also means regressions may only appear in one variant.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-O2 -mlittle-endian" } */`. Assembler/dump checks: `/* { dg-final { check-function-bodies "**" "" "" } } */`.

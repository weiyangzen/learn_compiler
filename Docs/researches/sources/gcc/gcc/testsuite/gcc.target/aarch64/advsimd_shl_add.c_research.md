# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd_shl_add.c

## Purpose
This code-generation test verifies that shifting AdvSIMD vectors left by one bit is strength-reduced into vector addition with itself. It covers six vector element layouts so the combine is checked across 64-bit and 128-bit vector modes.

## Important APIs/Data Structures
The file defines six vector typedefs, a single `FUNC` macro that emits `foo_<type>` functions, and regex-based expected function bodies in comments. There are no external headers because GCC vector extensions are enough for the source expression. Important local types: `typedef __INT64_TYPE__ __attribute__ ((vector_size (16))) v2di;`; `typedef int __attribute__ ((vector_size (16))) v4si;`; `typedef short __attribute__ ((vector_size (16))) v8hi;`; `typedef char __attribute__ ((vector_size (16))) v16qi;`; `typedef short __attribute__ ((vector_size (8))) v4hi;`; `typedef char __attribute__ ((vector_size (8))) v8qi;`. Key macros: `FUNC`. Notable builtin/intrinsic calls: `vector_size`.

## Control Flow
Each generated function computes `a << 1` on a vector parameter and returns it. DejaGnu's `check-function-bodies` then matches the saved assembly against the comment regexes, expecting `add v0, v0, v0` rather than a shift instruction.

## Dependencies
Dependencies are entirely on the AArch64 backend and the `check-function-bodies` DejaGnu helper. The file also uses `--save-temps -O1` to make the assembly inspection deterministic.

## Integration Points
It integrates with the vector combine/RTL optimization pipeline rather than the ACLE intrinsic layer. The interesting boundary is the backend's ability to canonicalize a shift-by-one vector pattern into an add.

## Risks
Regex-based body matching is brittle if register allocation or canonical instruction spelling changes. Because the same macro emits all functions, one typo in the macro would invalidate every subcase simultaneously.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-additional-options "--save-temps -O1" } */`. Assembler/dump checks: `/* { dg-final { check-function-bodies "**" "" "" } } */`.

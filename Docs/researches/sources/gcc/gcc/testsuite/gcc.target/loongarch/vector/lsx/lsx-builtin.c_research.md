# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-builtin.c

## Purpose
This file is a large compile-only LSX builtin coverage test. It builds a wrapper function for hundreds of `__builtin_lsx_*` entry points and pairs each wrapper with a `dg-final` assembler matcher so the GCC LoongArch backend must lower each builtin to the expected LSX mnemonic.

## Important APIs/data structures
The core API surface is the GCC builtin namespace, with 716 builtin invocations visible in this file. The wrappers cover major LSX families such as shifts, bit operations, arithmetic, widening arithmetic, floating-point comparisons, reciprocal-style operations, and immediate replication. The main data structures are custom vector typedefs like `v16i8`, `v8i16`, `v4i32`, `v2i64`, `v16u8`, `v4f32`, and `v2f64`, plus `__m128i`/`__m128`/`__m128d` aliases with `__may_alias__`.

## Control flow
There is no runtime control flow. The file is effectively a flat catalogue of tiny functions, each returning one LSX builtin result. The real "flow" is testsuite flow: DejaGnu compiles with `-mlsx`, then post-processes the generated assembly and checks that each wrapper name is paired once with the expected opcode text.

## Dependencies
This file depends on GCC's builtin recognition for LSX, LoongArch code generation under `-mlsx`, vector type support through GNU vector extensions, and DejaGnu directives such as `dg-do compile`, `dg-options`, and many `scan-assembler-times` checks. It is self-contained and does not include `lsxintrin.h`, which makes it more directly tied to builtin enablement than to the public intrinsic header layer.

## Integration points
It sits at the boundary between the C front end, builtin expansion, and the LoongArch backend assembler printer. It also indirectly validates that function naming and opcode selection remain stable enough for the testsuite's regexp checks. The late section covering `vfcmp_*` and `vrepli_*` shows that the file is intended as broad instruction-surface coverage rather than a narrow feature test.

## Risks
Because validation is purely textual assembly scanning, the test can miss semantic regressions if the backend still emits the right mnemonic with wrong operands or lane behavior. The file is also brittle against harmless assembler formatting changes and opcode spelling changes. Its size makes maintenance noisy: adding or renaming builtins requires synchronized edits in both wrappers and scan rules.

## Test/build signals
The build signal is successful compilation with `-mlsx`. The pass signal is one assembler hit per wrapper, for example matching `vsll.*`, `vadd.*`, `vabsd.*`, `vfcmp.*`, and `vldi` for `vrepli`. Any missing builtin support, disabled LSX lowering, or opcode mismatch will show up as a compile failure or a failed assembler scan.

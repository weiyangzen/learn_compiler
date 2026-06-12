# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1uwq_f32.c

## Purpose
This file checks that the AArch64 SVE2.1 ACLE load `svld1uwq_f32` and the overloaded alias `svld1uwq` both lower to `ld1w	{z0\.q}, p0/z, \[x0\]` when loading a single SVE vector of `float32_t` into `svfloat32_t`. The 16 `TEST_LOAD` expansions cover plain base addressing, register indexing, pointer arithmetic expressed through `svcnt*` helpers, and matching `_vnum` forms.

## Important APIs/Data Structures
- APIs under test: `svld1uwq_f32`, `svld1uwq`, `svld1uwq_vnum_f32`, and `svld1uwq_vnum`.
- Data shapes: `svfloat32_t` result vectors, `float32_t *` memory bases, predicate `p0`, and address operands modeled as `x0` plus optional `x1`.
- Address cases present in the file: register index multipliers `1`; VL-scaled forward labels `1, 7, 8`; VL-scaled backward labels `-1, -8, -9`; vnum forward labels `0, 1, 7, 8`, vnum backward labels `-1, -8, -9`, a dynamic `x1` vnum path.

## Control Flow
The file is entirely declarative. After the DejaGNU directives and `#pragma GCC target "+sve2p1"`, each comment block defines the expected assembly for one addressing mode and the following `TEST_LOAD` invocation expands a tiny function that the harness later matches against that regex.

## Dependencies
- `test_sve_acle.h` supplies the `TEST_LOAD` macro, the ACLE declarations, and the body-check glue used by the testsuite.
- `#pragma GCC target "+sve2p1"` and the top-level `dg-do` directives tie the file to AArch64 assemblers and compilers that understand SVE2.1 tuple-load syntax.
- The file also depends on DejaGNU support for `check-function-bodies` so the embedded regex comments become executable expectations.

## Integration Points
- Front-end integration: typed intrinsics and overloaded aliases must resolve to the same builtin family for this element type.
- Middle/back-end integration: GCC has to preserve the intended address expression long enough for the AArch64 expander and address combiner to choose the expected SVE load form.
- Testsuite integration: the function-body checker consumes the nearby regex comments, so comment text and generated symbol names are coupled.

## Risks
The test is sensitive to backend address canonicalization. Several comments already allow registerized constants for larger displacements, so future codegen changes that keep semantics but alter the exact increment/decrement instruction could require regex updates. The dynamic `x1` vnum case is stricter and expects `cntw`-driven address formation followed by a single load.

## Test/Build Signals
- `dg-do assemble` runs when `aarch64_asm_sve2p1_ok` is available; otherwise the file still requires a successful compile path.
- `dg-skip-if` excludes `-DSTREAMING_COMPATIBLE`, so the report should not treat this as a streaming-mode coverage test.
- `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }` means the decisive signal is assembly text matching, not runtime execution or linker output.

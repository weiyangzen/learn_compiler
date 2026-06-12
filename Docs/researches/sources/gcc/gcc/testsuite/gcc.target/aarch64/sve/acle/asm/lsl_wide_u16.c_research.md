# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/lsl_wide_u16.c

## Purpose
This file validates wide-count left shifts for `svuint16_t` lanes, where the shift amount comes from `svuint64_t` or a scalar `uint64_t` rather than a same-width count vector. It defines 33 wrappers, from `lsl_wide_u16_m_tied1` through `lsl_wide_16_u16_x_untied`, covering merge, zeroing, and x-form intrinsics.

## Important APIs/Data Structures
The critical APIs are `svlsl_wide_u16_m`, `svlsl_wide_m`, `svlsl_wide_n_u16_m`, `svlsl_wide_u16_z`, `svlsl_wide_z`, `svlsl_wide_n_u16_z`, `svlsl_wide_u16_x`, `svlsl_wide_x`, `svlsl_wide_n_u16_x` together with the `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_UNIFORM_ZX`, and `TEST_UNIFORM_Z` helpers. The key data structures are `svuint16_t` data vectors, `svuint64_t` shift vectors, predicate `p0`, and scalar counts that arrive in `x0`.

## Control Flow
The file is organized by predicate mode: `_m`, `_z`, then `_x`. Inside each block it exercises tied destination/source pairs, untied register allocation, vector-count forms, scalar-count splats, and immediate counts `1`, `15`, and `16` to distinguish encodable immediates from values that may require materialization.

## Dependencies
It depends on `test_sve_acle.h`, GCC's AArch64 assembler regex checker, and the backend's understanding of wide count operands in the SVE shift family. The `check-function-bodies "**" "" "-DCHECK_ASM"` directive makes the file a pure assembly-shape test.

## Integration Points
Integration happens at two places: overloaded intrinsic resolution must choose the wide-shift overloads, and the backend must place the count operand in `.d` form while preserving the destination lane width and the expected `movprfx` setup for `_z` and some untied `_x` cases.

## Risks
These tests are brittle around canonicalization choices. Equivalent rewrites between predicated and unpredicated x-forms, or between direct register reuse and explicit `movprfx`, can change the text without changing semantics. Immediate `16` cases are especially sensitive because the file distinguishes literal and synthesized count materialization.

## Test/Build Signals
The test/build signal comes entirely from `check-function-bodies "**" "" "-DCHECK_ASM"` and the inline asm regexes. The representative mnemonics are `lsl`, `mov`, `movprfx`, `add`, which collectively show whether GCC selected the wide-count `lsl` path and the expected setup instructions.

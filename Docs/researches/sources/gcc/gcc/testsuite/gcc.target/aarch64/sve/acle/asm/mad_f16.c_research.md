# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mad_f16.c

## Purpose
This file is a lowering test for SVE floating multiply-add on `svfloat16_t` lanes. It defines 35 wrappers, from `mad_f16_m_tied1` through `ptrue_mad_2_f16_x_untied`, to ensure that typed and overloaded `svmad` spellings preserve the expected instruction choice and alias handling for this element width.

## Important APIs/Data Structures
The important APIs are `svmad_f16_m`, `svmad_m`, `svmad_n_f16_m`, `svmad_f16_z`, `svmad_z`, `svmad_n_f16_z`, `svmad_f16_x`, `svmad_x`, `svmad_n_f16_x`, `svptrue_b16` together with the `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`, and `TEST_UNIFORM_ZD` helpers supplied by `test_sve_acle.h`. The active data structures are `svfloat16_t` accumulators and multiplicands, predicate `p0`, and a scalar FP register operand and immediate `2` for the `_n_` forms.

## Control Flow
The file is split by predicate semantics: `_m`, `_z`, and `_x`. Within each block it exercises tied accumulator cases, aliasing where the destination matches one of the multiplicands, untied register allocation, vector-versus-scalar third operands, and the backend's choice between the base op and accumulate-style alternatives such as `fmla`. The floating variants also end with all-true predicate cases built from `svptrue_b16`, `svptrue_b32`, or `svptrue_b64`.

## Dependencies
Dependencies are `test_sve_acle.h`, the SVE ACLE intrinsic set for multiply-add, and GCC's `check-function-bodies "**" "" "-DCHECK_ASM"` body scanner. The floating files additionally depend on predicate-construction intrinsics like `svptrue_b16` being lowered in a way that still leaves the surrounding asm regex stable.

## Integration Points
The critical integration point is operand tying across the ACLE wrapper and the AArch64 backend. The test comments do not just ask for the right mnemonic; they encode when GCC may reuse the destination, when it must stage with `movprfx`, and when an alias should be expressed as `fmad/fmla` rather than a different expansion.

## Risks
These wrappers are sensitive to backend canonicalization. Equivalent rewrites in register allocation, constant materialization, or alias-driven opcode choice can upset the regex even when the math is still correct. They also remain compile-only tests, so they do not validate numeric results, exception behavior, or predicate edge cases beyond the textual all-true path.

## Test/Build Signals
The file's build signal is the inline asm regex pass invoked by `check-function-bodies "**" "" "-DCHECK_ASM"`. The representative mnemonics are `fmad`, `mov`, `movprfx`, `fmov`, `fmla`, `ptrue`, and a pass indicates that GCC emitted the expected multiply-add shape for every wrapper.

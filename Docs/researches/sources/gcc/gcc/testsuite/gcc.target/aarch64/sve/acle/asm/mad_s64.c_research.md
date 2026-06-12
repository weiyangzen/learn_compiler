# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mad_s64.c

## Purpose
This file is a lowering test for SVE integer multiply-add on `svint64_t` lanes. It defines 28 wrappers, from `mad_s64_m_tied1` through `mad_11_s64_x_untied`, to ensure that typed and overloaded `svmad` spellings preserve the expected instruction choice and alias handling for this element width.

## Important APIs/Data Structures
The important APIs are `svmad_s64_m`, `svmad_m`, `svmad_n_s64_m`, `svmad_s64_z`, `svmad_z`, `svmad_n_s64_z`, `svmad_s64_x`, `svmad_x`, `svmad_n_s64_x` together with the `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`, and `TEST_UNIFORM_ZD` helpers supplied by `test_sve_acle.h`. The active data structures are `svint64_t` accumulators and multiplicands, predicate `p0`, and a scalar register operand and immediate `11` for the `_n_` forms.

## Control Flow
The file is split by predicate semantics: `_m`, `_z`, and `_x`. Within each block it exercises tied accumulator cases, aliasing where the destination matches one of the multiplicands, untied register allocation, vector-versus-scalar third operands, and the backend's choice between the base op and accumulate-style alternatives such as `mla`. The integer variants stop at the ordinary `_m`, `_z`, and `_x` families and do not add separate `svptrue` coverage.

## Dependencies
Dependencies are `test_sve_acle.h`, the SVE ACLE intrinsic set for multiply-add, and GCC's `check-function-bodies "**" "" "-DCHECK_ASM"` body scanner. The floating files additionally depend on predicate-construction intrinsics like `svptrue_*` being lowered in a way that still leaves the surrounding asm regex stable.

## Integration Points
The critical integration point is operand tying across the ACLE wrapper and the AArch64 backend. The test comments do not just ask for the right mnemonic; they encode when GCC may reuse the destination, when it must stage with `movprfx`, and when an alias should be expressed as `mad/mla` rather than a different expansion.

## Risks
These wrappers are sensitive to backend canonicalization. Equivalent rewrites in register allocation, constant materialization, or alias-driven opcode choice can upset the regex even when the math is still correct. They also remain compile-only tests, so they do not validate numeric results, exception behavior, or predicate edge cases beyond the textual all-true path.

## Test/Build Signals
The file's build signal is the inline asm regex pass invoked by `check-function-bodies "**" "" "-DCHECK_ASM"`. The representative mnemonics are `mad`, `mov`, `movprfx`, `mla`, and a pass indicates that GCC emitted the expected multiply-add shape for every wrapper.

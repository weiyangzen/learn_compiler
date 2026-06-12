# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mla_f16.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for 16-bit floating multiply-accumulate. It verifies that `svmla_f16_*` and overloaded `svmla_*` calls map onto the intended `fmla` or `fmad` encodings, with the expected `movprfx` setup when destination reuse is required.

## Important APIs/Data Structures
Primary APIs are the typed vector forms `svmla_f16_m`, `svmla_f16_z`, `svmla_f16_x`, the overloaded aliases `svmla_m/z/x`, and macro scaffolding from `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD`. The key data structure is `svfloat16_t` plus predicate register `p0`; auxiliary scalar inputs come from __fp16/float16_t and immediate literals where the file covers scalar forms. `.h` lane patterns in the regexes show the exact vector element width under test.

## Control Flow
The file walks `_m`, `_z`, and `_x` predicate behaviors, and for each one it covers tied and untied destination placements, scalar-register forms, and immediate constant forms. At the end, `svptrue_b16()` cases check the fully-active predicate shortcut path, allowing broad `... ptrue ...` regexes instead of pinning down every setup instruction. Floating-point constant cases distinguish immediates that can encode directly (such as `0.0` or `1.0`) from values like `2.0` that may require a separate `fmov` materialization. Because multiply-accumulate is not fully commutative in register allocation terms, several tied cases intentionally accept `fmad` as the preferred lowering when the addend lives in the destination.

## Dependencies
The only explicit source dependency is `#include "test_sve_acle.h"`, which supplies the ACLE declarations, the `TEST_*` macro harnesses, and the supporting typedefs used by the test cases. The file also depends on DejaGnu/GCC testsuite plumbing through the leading `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }` directive, which turns the adjacent comment regexes into assembly assertions after compilation.

## Integration Points
The file integrates ACLE typing for `svfloat16_t`, overloaded intrinsic resolution, and AArch64 SVE instruction selection for floating multiply-accumulate lowering and operand reordering. Each named function body is a narrow contract between the macro-generated C expression and the backend assembly matcher in the preceding comment block.

## Risks
The highest-risk area is operand reordering: backend updates can preserve arithmetic equivalence while changing whether GCC emits `fmla` or `fmad`, whether it reuses the destination, and whether `movprfx` appears in untied cases. The scalar-register and immediate cases also guard against accidental extra moves when a literal or scalar source should be folded directly.

## Test/Build Signals
The primary pass/fail signal is the `check-function-bodies` scan over the regex comments. This file contributes 35 named test function(s), covering representative labels such as `mla_f16_m_tied1`, `mla_f16_m_tied2`, and `ptrue_mla_2_f16_x_untied`. Expected instruction vocabulary includes `fmad, fmla, fmov, mov, movprfx, ptrue` and `ret`.

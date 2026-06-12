# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/cmla_f16.c

## Purpose
This file verifies that AArch64 SVE ACLE complex multiply-accumulate intrinsics for 16-bit floating-point lanes lower to `fcmla` with the expected merge or zeroing predication and with the correct destructive-register setup in tied and untied cases.

## Important APIs/data structures
Macro harnesses: `TEST_UNIFORM_Z`.
ACLE entry points: `svcmla_f16_m`, `svcmla_m`, `svcmla_f16_z`, `svcmla_z`, `svcmla_f16_x`, `svcmla_x`, `svptrue_b16`.
Type surface: `svfloat16_t`.
Predicate construction exercised here: `svptrue_b16`.

## Control flow
The file is a compile-time matrix of wrappers rather than executable control flow. It walks the legal complex rotation immediates and, for each one, covers merge (`_m`) and zeroing (`_z`) forms with tied destination cases first and untied `movprfx` cases after that.

## Dependencies
The file includes `test_sve_acle.h`, which supplies the local `TEST_*` wrapper macros and the surrounding ACLE test scaffolding. Its `dg-final` `check-function-bodies` directive with `-DCHECK_ASM` ties the file into the GCC DejaGnu compile-and-scan pipeline rather than any runtime execution path.

## Integration points
This file ties ACLE builtin selection to backend `fcmla` emission, including validation of rotation immediates and, for lane variants, lane-selector encoding. The tied and untied cases also integrate front-end intrinsic semantics with backend register-allocation rules around destructive destinations and `movprfx`.

## Risks
The main risk is incorrect handling of destructive destinations, since untied cases depend on precise `movprfx` insertion and tied cases depend on preserving the intended overlap.

## Test/build signals
Expected assembly signals include `cmla`, `fcmla`, `mov`, `movprfx`, `ptrue` plus a trailing `ret` in every wrapper. The rotation immediates `#0`, `#90`, `#180`, `#270` should remain visible in the checked `fcmla` patterns. `movprfx` should only appear in the untied or zeroing setups called out by the regex comments. The `svptrue` case is a build signal that predicate creation still matches the lane width expected by the intrinsic variant.

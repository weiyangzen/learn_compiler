# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/cmla_lane_f32.c

## Purpose
This file verifies that AArch64 SVE ACLE complex multiply-accumulate intrinsics for 32-bit floating-point lanes lower to `fcmla` with the correct selected lane and rotation immediate, while preserving the expected tied and untied destination register behavior.

## Important APIs/data structures
Macro harnesses: `TEST_UNIFORM_Z`.
ACLE entry points: `svcmla_lane_f32`, `svcmla_lane`.
Type surface: `svfloat32_t`.

## Control flow
The file is a straight compile-time sweep of wrappers rather than runtime logic. It starts by fixing lane 0 and varying the complex rotation immediates, then adds dedicated cases for the remaining legal lane selectors. Tied source/destination combinations are listed before the untied `movprfx` setup so the backend register preparation remains observable.

## Dependencies
The file includes `test_sve_acle.h`, which supplies the local `TEST_*` wrapper macros and the surrounding ACLE test scaffolding. Its `dg-final` `check-function-bodies` directive with `-DCHECK_ASM` ties the file into the GCC DejaGnu compile-and-scan pipeline rather than any runtime execution path.

## Integration points
This file ties ACLE builtin selection to backend `fcmla` emission, including validation of rotation immediates and, for lane variants, lane-selector encoding. The tied and untied cases also integrate front-end intrinsic semantics with backend register-allocation rules around destructive destinations and `movprfx`.

## Risks
The main risk is incorrect handling of destructive destinations, since untied cases depend on precise `movprfx` insertion and tied cases depend on preserving the intended overlap. Lane variants add another regression point because both the lane selector and the rotation immediate must survive builtin folding and instruction selection unchanged.

## Test/build signals
Expected assembly signals include `cmla`, `fcmla`, `mov`, `movprfx` plus a trailing `ret` in every wrapper. The rotation immediates `#0`, `#90`, `#180`, `#270` should remain visible in the checked `fcmla` patterns. `movprfx` should only appear in the untied or zeroing setups called out by the regex comments.

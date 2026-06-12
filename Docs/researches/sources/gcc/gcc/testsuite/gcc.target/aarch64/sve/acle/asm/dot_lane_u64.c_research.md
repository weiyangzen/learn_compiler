# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dot_lane_u64.c

## Purpose
Checks that ACLE lane dot-product intrinsics in `dot_lane_u64.c` lower to the expected `udot` instruction form for svuint64_t accumulation from 16-bit inputs. The file is specifically about accumulator aliasing, lane-immediate selection, and forced lane-register operands rather than functional execution.

## Important APIs/data structures
Uses `svdot_lane_u64` and the overloaded `svdot_lane` through `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, and `TEST_DUAL_LANE_REG`. The important data shapes are the destination accumulator vector, the multiplicand vector, and the lane source vector whose indexed element is encoded directly in the final instruction.

## Control flow
Each macro expansion builds one function whose body is a single intrinsic call. The sequence moves through tied destination cases, reversed-operand cases that require a temporary copy of the accumulator, an untied case that expects `movprfx`, then named lane immediates plus forced lane-register cases (`z15`/`z16` or `z8`/`z16`) that check register-allocation edge cases around lane-encoded operands. The surrounding comment block supplies the regex that `check-function-bodies` must match.

## Dependencies
All files include `test_sve_acle.h`, which defines `INVOKE` and the `TEST_*` macro wrappers used to build callable test functions in both `TEST_FULL` and overload modes. The leading `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the block comments become assembly regex expectations checked by the GCC testsuite harness. `TEST_DUAL_LANE_REG` is especially important here because it binds physical SVE registers and prevents the compiler from freely renaming the lane source.

## Integration points
These tests sit in the SVE ACLE asm coverage suite and validate the interface between ACLE dot-lane builtins, AArch64 SVE instruction selection, and register allocation when lane operands must come from a specific architectural register.

## Risks
The main regression surface is backend codegen: wrong lane index encoding, loss of `udot` selection, or extra moves when tied/untied accumulators are mishandled. Because the checks are regex-based assembly expectations, benign scheduling changes can also require updates if they alter the exact prologue used for the forced-register cases.

## Test/build signals
The only build signal is successful compilation under the GCC AArch64 SVE testsuite plus a passing `check-function-bodies` match for every generated function. Failures usually indicate instruction-selection or register-allocation changes rather than runtime faults.

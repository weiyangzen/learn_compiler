# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/subhnt_s16.c

## Purpose
This file verifies `subhnt` intrinsics, which combine an existing narrow destination with the high half of a subtract result, and it explicitly checks both preferred and fallback register-allocation sequences.

## Important APIs/Data Structures
- Test macros: `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_DUAL_ZX` separate direct dual-vector cases from reversed-result and scalar-operand cases.
- ACLE entry points: `svsubhnt`, `svsubhnt_n_s16`, `svsubhnt_s16` plus overloaded `svsubhnt`.
- Data model: a narrow destination vector carried in the first operand, two wider source vectors or one wider vector plus scalar, and explicit dependence on register allocation because the destination also preserves lanes.

## Control Flow
The flow is a compact catalog of representative register-allocation scenarios: a directly tied destination, reversed operand order, an untied destination that may require an extra move, then scalar-register and scalar-immediate forms. The file also marks some cases as "Bad RA choice" and accepts multiple equivalent instruction orders. Each macro instance defines a single function and the surrounding comment expresses either one required sequence or an alternation of acceptable ones.

## Dependencies
- `#include "test_sve_acle.h"` supplies the `TEST_*` macros and the check harness symbols used throughout the file.
- The file depends on the AArch64 ACLE frontend, the SVE-capable backend, and regex-based assembly body checking rather than runtime execution.

## Integration Points
This test covers a tricky integration point where the ACLE intrinsic carries an incoming narrow destination while also requiring a derived result from wider operands. That makes it sensitive to register allocation, move insertion, and the backend’s willingness to accept multiple equivalent sequences for the same semantic operation.

## Risks
- This file is explicitly register-allocation sensitive and already documents non-preferred sequences, so future allocator changes are a real maintenance risk.
- Because the destination carries preexisting narrow lanes, silent miscompiles could come from lane-placement mistakes even if a superficially similar opcode still appears.

## Test/Build Signals
- `check-function-bodies` is the decisive signal: passing means each generated function body matched the expected regex for the opcode sequence.

# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/sublbt_s16.c

## Purpose
This file verifies `sublbt` widening-subtract intrinsics, confirming that the ACLE form selected by the filename maps to the intended signed or unsigned bottom/top-half operation.

## Important APIs/Data Structures
- Test macros: `TEST_TYPE_CHANGE_Z`, `TEST_TYPE_CHANGE_ZX` generate vector-vector and vector-scalar wrappers with changed result types.
- ACLE entry points: `svsublbt`, `svsublbt_n_s16`, `svsublbt_s16` together with the overloaded short form.
- Data model: a wider source element type narrowed or widened according to the operation, with immediate and `x0` scalar materialization cases present in the file.

## Control Flow
The file is a straight-line list of macro invocations. Each case defines a small wrapper around one typed intrinsic spelling and one overloaded alias, then anchors the expected opcode sequence in a comment consumed by `check-function-bodies`. The cases cover tied operands, untied operands, and scalar materialization through `x0` or an immediate literal. The file contains 7 such checks.

## Dependencies
- `#include "test_sve_acle.h"` supplies the `TEST_*` macros and the check harness symbols used throughout the file.
- The file depends on the AArch64 ACLE frontend, the SVE-capable backend, and regex-based assembly body checking rather than runtime execution.

## Integration Points
This file connects the ACLE intrinsic spelling to one concrete opcode family, here primarily `sublbt`, `ssublbt`. It confirms that GCC preserves the signedness, lane-width transition, and scalar-materialization behavior implied by the intrinsic suffixes and overloaded aliases.

## Risks
- The typed and overloaded intrinsic spellings must stay equivalent; a frontend overload bug could affect only one spelling while leaving the opcode family unchanged in another case.
- Scalar materialization through `mov` is part of the asserted pattern, so changes in constant handling or register selection may require coordinated regex updates.

## Test/Build Signals
- `check-function-bodies` is the decisive signal: passing means each generated function body matched the expected regex for the opcode sequence.

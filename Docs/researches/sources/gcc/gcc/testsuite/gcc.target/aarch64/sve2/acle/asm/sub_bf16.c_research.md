# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/sub_bf16.c

## Purpose
This file verifies BF16 subtraction ACLE intrinsics, checking that masked, zeroing, and merging forms map onto `bfsub` or immediate-materialized `bfadd` sequences with the expected `movprfx` setup for tied and untied register cases.

## Important APIs/Data Structures
- Test macros: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD` cover vector-vector and vector-scalar BF16 cases.
- ACLE entry points: `svsub_bf16_m`, `svsub_bf16_x`, `svsub_bf16_z`, `svsub_m`, `svsub_n_bf16_m`, `svsub_n_bf16_x`, `svsub_n_bf16_z`, `svsub_x`, `svsub_z`. The file checks explicit BF16 names and overloaded aliases.
- Data model: `svbfloat16_t` vectors, `__bf16` scalar arguments, and predicate-controlled `_m`, `_z`, and `_x` forms.

## Control Flow
The test walks through `_m`, `_z`, and `_x` forms in turn. Inside each section it checks tied destination cases, untied cases that need `movprfx`, scalar-register BF16 operands, and immediate constants that may be turned into `bfadd` with a negated literal instead of a standalone subtract. Every case is encoded as a macro-generated function whose comment block is the reference assembly.

## Dependencies
- `#include "test_sve_acle.h"` supplies the `TEST_*` macros and the check harness symbols used throughout the file.
- Target pragmas enable `+sve-b16b16`, `+sme2` for files that need SVE2.1 or BF16-specific instruction availability.
- The file depends on the AArch64 ACLE frontend, the SVE-capable backend, and regex-based assembly body checking rather than runtime execution.

## Integration Points
This file exercises the BF16 ACLE layer, predication semantics, and backend selection between `bfsub` and `bfadd` encodings. It also validates the interaction between the frontend’s overloaded API and backend `movprfx` insertion rules for predicated destructive operations.

## Risks
- Immediate BF16 cases intentionally allow subtraction to become addition with a negated constant; a backend change in canonical form could break the regex without breaking correctness.
- Predicated destructive operations depend on `movprfx` placement, which is a common source of backend regressions and test brittleness.

## Test/Build Signals
- `check-function-bodies` is the decisive signal: passing means each generated function body matched the expected regex for the opcode sequence.
- Build requirements come from the in-file target pragmas: `+sve-b16b16`, `+sme2`.

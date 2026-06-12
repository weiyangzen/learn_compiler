# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/args_1.c

## Purpose
Checks SVE PCS argument passing and stack/register layout for a specific mix of tuple vectors, predicates, and address operands. The active DejaGNU mode is `compile`. Compilation is driven with `-O -mtune=generic -g`.

## Important APIs/Data Structures
- SVE data types touched: `__SVBool_t` (opaque SVE predicate return/argument type used by some PCS tests).
- Defined entry points/helpers: `callee_pred`, `caller_pred`.
- SVE intrinsics used: `svbrkpa_z` (predicate break-before operation), `svbrkpb_z` (predicate break-after operation), `svbrka_z` (predicate merge/break operation), `svptrue_pat_b8` (patterned predicate over byte lanes), `svptrue_pat_b16` (patterned predicate over halfword lanes), `svptrue_pat_b32` (patterned predicate over word lanes), `svptrue_pat_b64` (patterned predicate over doubleword lanes).
- Attributes/signals in source: `noipa, optimize("schedule-insns"`, `noipa`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- `check-function-bodies` is used, so control-flow expectations are expressed as regex-style whole-function assembly bodies rather than isolated opcode counts.

## Dependencies
- System headers: `<arm_sve.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O -mtune=generic -g`.
- Target gating: `lp64`.

## Integration Points
- The callee/caller pair is the key ABI integration surface: one side materializes the PCS contract and the other forces GCC to marshal values through registers and stack slots.
- Direct ACLE intrinsic use makes the file sensitive to both frontend SVE typing and backend lowering decisions.

## Risks
- ABI tests are brittle against harmless prologue/epilogue reshaping, register-allocation changes, or updated debug/stack-clash behavior.

## Test/Build Signals
- Mode: `compile`.
- Options: `-O -mtune=generic -g`.
- Body-level regex checking is enabled with `check-function-bodies`.

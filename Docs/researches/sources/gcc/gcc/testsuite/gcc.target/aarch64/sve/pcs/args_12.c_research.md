# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/args_12.c

## Purpose
Checks SVE PCS argument passing and stack/register layout for a specific mix of tuple vectors, predicates, and address operands. The active DejaGNU mode is `compile`. Compilation is driven with `-O -fno-stack-clash-protection -g`.

## Important APIs/Data Structures
- SVE data types touched: `svcount_t` (SVE count/streaming counter type), `svbool_t` (predication mask type).
- Defined entry points/helpers: `callee_1`, `callee_2`, `callee_3`, `callee_4`, `callee_5`, `callee_6`, `callee_7`, `caller_1`, `caller_3`, `caller_4`, `caller_5`, `caller_7`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- `check-function-bodies` is used, so control-flow expectations are expressed as regex-style whole-function assembly bodies rather than isolated opcode counts.

## Dependencies
- System headers: `<arm_sve.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O -fno-stack-clash-protection -g`.

## Integration Points
- The callee/caller pair is the key ABI integration surface: one side materializes the PCS contract and the other forces GCC to marshal values through registers and stack slots.

## Risks
- ABI tests are brittle against harmless prologue/epilogue reshaping, register-allocation changes, or updated debug/stack-clash behavior.

## Test/Build Signals
- Mode: `compile`.
- Options: `-O -fno-stack-clash-protection -g`.
- Body-level regex checking is enabled with `check-function-bodies`.

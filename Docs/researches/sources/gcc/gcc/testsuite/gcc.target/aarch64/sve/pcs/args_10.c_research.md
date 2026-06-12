# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/args_10.c

## Purpose
Checks SVE PCS argument passing and stack/register layout for a specific mix of tuple vectors, predicates, and address operands. The active DejaGNU mode is `compile`. Compilation is driven with `-O -fno-stack-clash-protection -g`.

## Important APIs/Data Structures
- SVE data types touched: `svfloat32x4_t`, `svfloat64x4_t`.
- Defined entry points/helpers: `callee`, `caller`.
- SVE intrinsics used: `svld4`, `svptrue_b8` (full predicate over byte lanes).
- Assembly operations under test: `ld4w` (4-way structured word load), `ld4d` (4-way structured doubleword load).
- Attributes/signals in source: `noipa`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- Final `scan-assembler` directives (6 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.
- `check-function-bodies` is used, so control-flow expectations are expressed as regex-style whole-function assembly bodies rather than isolated opcode counts.

## Dependencies
- System headers: `<arm_sve.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O -fno-stack-clash-protection -g`.

## Integration Points
- The callee/caller pair is the key ABI integration surface: one side materializes the PCS contract and the other forces GCC to marshal values through registers and stack slots.
- Direct ACLE intrinsic use makes the file sensitive to both frontend SVE typing and backend lowering decisions.
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- ABI tests are brittle against harmless prologue/epilogue reshaping, register-allocation changes, or updated debug/stack-clash behavior.

## Test/Build Signals
- Mode: `compile`.
- Options: `-O -fno-stack-clash-protection -g`.
- Assembler checks: `ld4w`, `ld4d` across 6 final scan directives.
- Body-level regex checking is enabled with `check-function-bodies`.

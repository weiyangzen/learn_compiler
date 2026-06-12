# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/args_3.c

## Purpose
Checks SVE PCS argument passing and stack/register layout for a specific mix of tuple vectors, predicates, and address operands. The active DejaGNU mode is `compile`. Compilation is driven with `-O -fno-stack-clash-protection -g`.

## Important APIs/Data Structures
- SVE data types touched: `svuint8_t` (unsigned 8-bit scalable vector), `svuint16_t` (unsigned 16-bit scalable vector), `svuint32_t` (unsigned 32-bit scalable vector), `svuint64_t` (unsigned 64-bit scalable vector), `svbool_t` (predication mask type).
- Defined entry points/helpers: `callee_uint`, `caller_uint`.
- SVE intrinsics used: `svst1`, `svdup_u8` (duplicate unsigned byte scalar into vector), `svdup_u16` (duplicate unsigned halfword scalar into vector), `svdup_u32` (duplicate unsigned word scalar into vector), `svdup_u64` (duplicate unsigned doubleword scalar into vector), `svptrue_pat_b8` (patterned predicate over byte lanes), `svptrue_pat_b16` (patterned predicate over halfword lanes), `svptrue_pat_b32` (patterned predicate over word lanes).
- Assembly operations under test: `mov` (move), `st1b` (byte store), `ptrue` (all-true predicate creation).
- Attributes/signals in source: `noipa`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- Final `scan-assembler` directives (13 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.
- `check-function-bodies` is used, so control-flow expectations are expressed as regex-style whole-function assembly bodies rather than isolated opcode counts.

## Dependencies
- System headers: `<arm_sve.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O -fno-stack-clash-protection -g`.
- Target gating: `lp64`.

## Integration Points
- The callee/caller pair is the key ABI integration surface: one side materializes the PCS contract and the other forces GCC to marshal values through registers and stack slots.
- Direct ACLE intrinsic use makes the file sensitive to both frontend SVE typing and backend lowering decisions.
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- ABI tests are brittle against harmless prologue/epilogue reshaping, register-allocation changes, or updated debug/stack-clash behavior.

## Test/Build Signals
- Mode: `compile`.
- Options: `-O -fno-stack-clash-protection -g`.
- Assembler checks: `mov`, `st1b`, `ptrue` across 13 final scan directives.
- Body-level regex checking is enabled with `check-function-bodies`.

# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/args_4.c

## Purpose
Checks SVE PCS argument passing and stack/register layout for a specific mix of tuple vectors, predicates, and address operands. The active DejaGNU mode is `compile`. Compilation is driven with `-O -fno-stack-clash-protection -g`.

## Important APIs/Data Structures
- SVE data types touched: `svfloat16_t` (half-precision scalable vector), `svfloat32_t` (single-precision scalable vector), `svfloat64_t` (double-precision scalable vector), `svbool_t` (predication mask type).
- Defined entry points/helpers: `callee_float`, `caller_float`.
- SVE intrinsics used: `svst1`, `svdup_f16` (duplicate half float scalar into vector), `svdup_f32` (duplicate float scalar into vector), `svdup_f64` (duplicate double scalar into vector), `svptrue_pat_b8` (patterned predicate over byte lanes), `svptrue_pat_b16` (patterned predicate over halfword lanes), `svptrue_pat_b32` (patterned predicate over word lanes).
- Assembly operations under test: `mov` (move), `st1h` (halfword store), `ptrue` (all-true predicate creation).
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
- Assembler checks: `mov`, `st1h`, `ptrue` across 13 final scan directives.
- Body-level regex checking is enabled with `check-function-bodies`.

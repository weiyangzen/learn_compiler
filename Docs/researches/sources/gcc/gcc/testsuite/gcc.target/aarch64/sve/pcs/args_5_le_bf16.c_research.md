# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/args_5_le_bf16.c

## Purpose
This compile-only PCS test checks how bfloat16 scalable vectors are passed when a stacked `sv*x2_t` tuple sits between register-resident tuple/vector arguments and predicate arguments under little-endian code generation. It exists to catch wrong stack-slot ordering, lane-order swaps, or missed predicate materialization in the callee.

## Important APIs/data structures
local functions: __attribute__; ACLE entry points: svst2, svst4, svst3, svst1_bf16, svptrue_b8, svld4_vnum_bf16, svld3_vnum_bf16, svld2_vnum_bf16, svld1_vnum_bf16, svptrue_pat_b8, svptrue_pat_b16, svptrue_pat_b32, and 1 more; attributes/macros affecting ABI: noipa.

## Control flow
The `caller` builds four SVE arguments with `svld4_vnum_*`, `svld3_vnum_*`, `svld2_vnum_*`, and `svld1_vnum_*`, then forms four patterned predicates and calls `callee`. Inside `callee`, the stacked tuple is stored first with `svst2`, followed by register-resident tuple stores (`svst4`, `svst3`) and a final single-vector store. The `dg-final` regexes assert the expected load order from the stack and the expected `ptrue` patterns.

## Dependencies
target pragma: arm_sve.h; attributes: noipa; SVE ACLE intrinsics: svst2, svst4, svst3, svst1_bf16, svptrue_b8, svld4_vnum_bf16, svld3_vnum_bf16, svld2_vnum_bf16, svld1_vnum_bf16, svptrue_pat_b8, and 3 more; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; function-body regexes are the primary oracle for prologue/epilogue or call-lowering shape; extra assembler regexes pin down specific instructions, offsets, or absences.

## Risks
The main risk is silent ABI drift: a wrong stack offset, tuple-lane reversal, or predicate-width mismatch could still compile cleanly but break interoperation with separately compiled code or assembly. The little-endian variants exist because lane packing and spill/reload sequences are especially easy to get wrong there.

## Test/build signals
`dg-do`: compile; `dg-options`: -O -mlittle-endian -fno-stack-clash-protection -g; `dg-final` blocks: 11; `check-function-bodies`: 1; `scan-assembler*`: 10; `dg-error`: 0.

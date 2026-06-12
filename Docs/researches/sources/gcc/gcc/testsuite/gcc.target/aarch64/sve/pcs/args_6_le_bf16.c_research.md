# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/args_6_le_bf16.c

## Purpose
This compile-only PCS test exercises a denser mixed-argument case for bfloat16 scalable vectors: register tuples, two stacked SVE arguments, and predicate parameters under little-endian code generation. It checks both tuple-sized and scalar-sized stack accesses so the ABI handling remains correct when arguments spill out of the normal z/p register banks.

## Important APIs/data structures
local functions: __attribute__; ACLE entry points: svst4_bf16, svst2_bf16, svst3_bf16, svst1_bf16, svptrue_b8, svld3_vnum_bf16, svld2_vnum_bf16, svld4_vnum_bf16, svld1_vnum_bf16, svptrue_pat_b8, svptrue_pat_b16, svptrue_pat_b32; attributes/macros affecting ABI: noipa.

## Control flow
The file defines two callees that cover two stacked-argument shapes: `callee1` consumes a stacked `sv*x4_t`, while `callee2` consumes a stacked single vector. The `caller` constructs the argument pack with a mix of negative and positive `vnum` loads plus patterned predicates, then drives the main path through `callee1`. Assembler checks verify that the stacked pieces are reloaded from the right offsets and then written back in the expected lane order.

## Dependencies
target pragma: arm_sve.h; attributes: noipa; SVE ACLE intrinsics: svst4_bf16, svst2_bf16, svst3_bf16, svst1_bf16, svptrue_b8, svld3_vnum_bf16, svld2_vnum_bf16, svld4_vnum_bf16, svld1_vnum_bf16, svptrue_pat_b8, and 2 more; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; function-body regexes are the primary oracle for prologue/epilogue or call-lowering shape; extra assembler regexes pin down specific instructions, offsets, or absences.

## Risks
The main risk is silent ABI drift: a wrong stack offset, tuple-lane reversal, or predicate-width mismatch could still compile cleanly but break interoperation with separately compiled code or assembly. The little-endian variants exist because lane packing and spill/reload sequences are especially easy to get wrong there.

## Test/build signals
`dg-do`: compile; `dg-options`: -O -mlittle-endian -fno-stack-clash-protection -fno-cprop-registers -fdisable-rtl-combine -g; `dg-final` blocks: 10; `check-function-bodies`: 1; `scan-assembler*`: 9; `dg-error`: 0.

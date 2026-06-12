# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/args_9.c

## Purpose
This compile-only test stresses predicate passing and returning when many SVE vector and predicate arguments overflow the available PCS registers. Its main purpose is to ensure stacked predicates are written and reloaded from the expected offsets.

## Important APIs/data structures
local functions: __attribute__; ACLE entry points: svld4, svdup_s64, svdup_s32, svdup_s16, svdup_s8, svdup_u64, svdup_u32, svdup_u16, svdup_u8, svptrue_pat_b8, svptrue_pat_b16, svptrue_pat_b32, and 2 more; attributes/macros affecting ABI: noipa.

## Control flow
The `caller` constructs many stacked SVE data and predicate arguments, ending with two extra predicate values beyond the normal register budget. The `callee` simply returns the final stacked predicate, letting the generated assembly show which stack slot GCC chose. The `caller` then counts active predicate lanes with `svcntp_b8`, which keeps the returned predicate live across the call.

## Dependencies
headers: <arm_sve.h>; attributes: noipa; SVE ACLE intrinsics: svld4, svdup_s64, svdup_s32, svdup_s16, svdup_s8, svdup_u64, svdup_u32, svdup_u16, svdup_u8, svptrue_pat_b8, and 4 more; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; function-body regexes are the primary oracle for prologue/epilogue or call-lowering shape; extra assembler regexes pin down specific instructions, offsets, or absences.

## Risks
The main risk is silent ABI drift: a wrong stack offset, tuple-lane reversal, or predicate-width mismatch could still compile cleanly but break interoperation with separately compiled code or assembly. The default-endian variants exist because lane packing and spill/reload sequences are especially easy to get wrong there.

## Test/build signals
`dg-do`: compile; `dg-options`: -O -g; `dg-final` blocks: 3; `check-function-bodies`: 1; `scan-assembler*`: 2; `dg-error`: 0.

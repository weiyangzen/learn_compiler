# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zfbfmin-bf16_float_libcall_convert.c

## Purpose
This compile-only RISC-V test focuses on BF16/Zfbfmin arithmetic and conversion support and uses
testsuite directives to verify backend behavior instead of program output. The source drives the
backend through helper routines such as hf_to_bf, bf_to_hf, sf_to_bf, bf_to_sf.

## Important APIs/Data Structures
Defined functions: hf_to_bf, bf_to_hf, sf_to_bf, bf_to_sf, df_to_bf, bf_to_df, tf_to_bf, bf_to_tf.
File-scope state or declarations include extern __bf16 bf, extern _Float16 hf, extern float sf,
extern double df.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 8 function(s), with prominent entry points
hf_to_bf, bf_to_hf, sf_to_bf, bf_to_sf, df_to_bf.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv32i_zfbfmin -mabi=ilp32f -O"
{ target { rv32 } } }; { dg-options "-march=rv64i_zfbfmin -mabi=lp64f -O" { target { rv64 } } }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv32i_zfbfmin -mabi=ilp32f -O" {
target { rv32 } } }; { dg-options "-march=rv64i_zfbfmin -mabi=lp64f -O" { target { rv64 } } }; { dg-
final { scan-assembler-times "fcvt.bf16.s" 4 } }; { dg-final { scan-assembler-times "fcvt.s.bf16" 4
} }; { dg-final { scan-assembler-times "fcvt.h.s" 1 } }; { dg-final { scan-assembler-times
"fcvt.s.h" 1 } }; { dg-final { scan-assembler-times "call\t__truncdfsf2" 1 } }.

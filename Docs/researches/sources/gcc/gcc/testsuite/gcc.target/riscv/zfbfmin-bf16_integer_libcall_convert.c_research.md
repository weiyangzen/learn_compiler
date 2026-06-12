# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zfbfmin-bf16_integer_libcall_convert.c

## Purpose
This compile-only RISC-V test focuses on BF16/Zfbfmin arithmetic and conversion support and uses
testsuite directives to verify backend behavior instead of program output. The observed checks
concentrate on emitted or forbidden patterns such as bf ti, bf uti, ti bf, uti bf.

## Important APIs/Data Structures
Defined functions: qi_to_bf, uqi_to_bf, bf_to_qi, bf_to_uqi, hi_to_bf, uhi_to_bf, bf_to_hi,
bf_to_uhi. File-scope state or declarations include extern __bf16 bf, extern signed char qi, extern
unsigned char uqi, extern signed short hi. Feature-detection macros referenced: __riscv_xlen.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 20 function(s), with prominent entry points
qi_to_bf, uqi_to_bf, bf_to_qi, bf_to_uqi, hi_to_bf. Visible branching/loop structure includes 1 `if`
occurrence(s).

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv32i_zfbfmin -mabi=ilp32f -O"
{ target { rv32 } } }; { dg-options "-march=rv64i_zfbfmin -mabi=lp64f -O" { target { rv64 } } }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source. It also integrates with post-compilation assembler
scanning, where patterns like bf ti, bf uti, ti bf, uti bf serve as the observable contract.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv32i_zfbfmin -mabi=ilp32f -O" {
target { rv32 } } }; { dg-options "-march=rv64i_zfbfmin -mabi=lp64f -O" { target { rv64 } } }; void
ti_to_bf () { bf = ti; } /* { dg-final { scan-assembler-times "call\t__floattibf" 1 { target { rv64
} } } }; void uti_to_bf () { bf = uti; } /* { dg-final { scan-assembler-times "call\t__floatuntibf"
1 { target { rv64 } } } }; void bf_to_ti () { ti = bf; } /* { dg-final { scan-assembler-times
"call\t__fixsfti" 1 { target { rv64 } } } }; void bf_to_uti () { uti = bf; } /* { dg-final { scan-
assembler-times "call\t__fixunssfti" 1 { target { rv64 } } } }; { dg-final { scan-assembler-times
"fcvt.bf16.s" 4 } }.
